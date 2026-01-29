# Linux Essentials — Task 2: Users, Permissions, Logs

## Goal

Demonstrate practical Linux administration fundamentals:
- User + privilege management (least privilege)
- File permissions and ACLs
- Logs and process monitoring for troubleshooting

---

## Environment

- **OS:** Ubuntu/Debian-based Linux  
- **Tools:** `adduser`, `usermod`, `id`, `groups`, `chmod`, `chown`, `getfacl`, `journalctl`, `ps`, `htop`  
- **Evidence location:** `./evidence/`

---

## Task 2.1 — User & Privilege Management

### Commands executed

```bash
sudo adduser testuser
sudo usermod -aG sudo testuser
groups testuser
id testuser
```

### Verification steps

```bash
# Before sudo access (expected: fails)
su - testuser
apt update
exit

# After sudo access (expected: works)
su - testuser
sudo -l
sudo apt update
exit
```

### Command history snippet

```bash
history | tail -n 30
```

### Why least privilege matters

Least privilege reduces risk by ensuring accounts only have the permissions required to do their job:
- Limits blast radius if credentials are compromised  
- Reduces damage from mistakes (accidental deletes, misconfigurations)  
- Helps auditing and accountability (privileged actions can be traced)

### When sudo access should be restricted

Sudo should be limited in production and shared environments:
- Only administrators or break-glass accounts should have sudo  
- Prefer fine-grained sudo rules (allow only required commands)  
- Avoid giving sudo to service accounts and general users

---

## Task 2.2 — File Permissions & ACLs

### `rwx` meaning

Permissions are evaluated in this order:
1. User (owner)
2. Group
3. Others

For files:
- `r`: read contents  
- `w`: modify contents  
- `x`: execute  

For directories:
- `r`: list filenames  
- `w`: create/delete/rename entries  
- `x`: traverse (cd into directory)

### Numeric permission mapping

| Value | Binary | Meaning |
|--------|---------|----------|
| 0 | 000 | --- |
| 1 | 001 | --x |
| 2 | 010 | -w- |
| 3 | 011 | -wx |
| 4 | 100 | r-- |
| 5 | 101 | r-x |
| 6 | 110 | rw- |
| 7 | 111 | rwx |

*(Where r=4, w=2, x=1)*

### Permission examples (`chmod` / `chown`)

```bash
mkdir -p ~/perm-lab && cd ~/perm-lab
echo "secret" > secrets.txt
ls -l secrets.txt

# Numeric chmod
chmod 600 secrets.txt
ls -l secrets.txt

# Symbolic chmod (equivalent)
chmod u=rw,go= secrets.txt
ls -l secrets.txt

# Directory permissions example
mkdir shared
chmod 700 shared
ls -ld shared

# Ownership change
sudo touch owned-by-root.txt
ls -l owned-by-root.txt
sudo chown testuser:testuser owned-by-root.txt
ls -l owned-by-root.txt
```

### ACL inspection and example

ACLs extend basic user/group/others permissions to allow per-user or per-group exceptions.

```bash
sudo apt install -y acl

touch acl-demo.txt
echo "acl data" > acl-demo.txt

# Grant testuser read-only via ACL
setfacl -m u:testuser:r acl-demo.txt
getfacl acl-demo.txt

# Cleanup ACL
setfacl -b acl-demo.txt
getfacl acl-demo.txt
```

---

## Task 2.3 — Logs & Process Monitoring

### SSH logs

```bash
sudo systemctl status ssh
sudo journalctl -u ssh --no-pager -n 100
```

**Evidence:** Screenshot stored in `./evidence/journalctl-ssh.png`

### Live log monitoring

```bash
sudo journalctl -f
```

### How logs help detect brute-force attempts

SSH brute-force often appears as:
- Repeated **"Failed password"** attempts  
- Multiple attempts from the same IP  
- Attempts against non-existent users (**"Invalid user"**)

Example filter:

```bash
sudo journalctl -u ssh --since "today" | grep -i "failed\|invalid\|authentication"
```

### Process checks

```bash
ps aux | grep -E "ssh|apache2|nginx"
htop
```

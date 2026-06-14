# Linux Backup and Restore

## Scenario

Critical application files needed to be backed up and restored to verify data recovery procedures.

## Objective

Create a backup archive, validate its contents, restore the files, and verify data integrity.

## Commands Used

```bash
mkdir -p /backup /original /restore

echo "Database config" > /original/config.txt
echo "User data" > /original/users.txt
echo "Important logs" > /original/application.log

tar -czf /backup/backup.tar.gz /original

tar -tzf /backup/backup.tar.gz

tar -xzf /backup/backup.tar.gz -C /restore --strip-components=1

ls -la /restore/
```

## Verification

Backup archive created:

```text
-rw-r--r-- 1 root root 244 Jun 14 01:38 /backup/backup.tar.gz
```

Archive contents verified:

```text
original/
original/application.log
original/config.txt
original/users.txt
```

Files restored successfully:

```text
application.log
config.txt
users.txt
```

## Skills Demonstrated

- Linux Administration
- Shell Scripting
- Backup Management
- Disaster Recovery
- File Restoration
- Archive Management
- Data Integrity Verification
- Technical Documentation<img width="725" height="679" alt="Screenshot 2026-06-13 at 8 41 04 PM" src="https://github.com/user-attachments/assets/f70b3bdc-f714-459b-a7c8-3214e927a0e1" />

# NFS Mount Procedure

This document outlines the steps required to install NFS utilities, configure an AWS EFS mount, and migrate existing data to the new volume.

> ⚠️ Replace `EFS_FILESYSTEM_ID`, `AWS_REGION`, and paths below with your own values before running.

## Step 1: Install NFS Client Utilities
Installs the necessary packages to support NFS mounting on the system.
```bash
apt install nfs-common
```

## Step 2: Reload Systemd Daemon
Reloads the system manager configuration to ensure all changes are recognized.
```bash
systemctl daemon-reload
```

## Step 3: Backup Existing Data Directory
Renames the existing upload directory to create a backup before mounting the new volume.
```bash
mv /home/app/upload /home/app/upload_backup
```

## Step 4: Recreate Mount Point
Creates a fresh, empty directory to serve as the mount point for the EFS volume.
```bash
mkdir -p /home/app/upload
```

## Step 5: Set Permissions
Ensures the current user owns the mount point directory.
```bash
chown -R $USER:$USER /home/app/upload
```

## Step 6: Configure File System Table (fstab)
Add this line to `/etc/fstab` to ensure the EFS volume mounts automatically on boot.
```
EFS_FILESYSTEM_ID.efs.AWS_REGION.amazonaws.com:/ /home/app/upload nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev 0 0
```

## Step 7: Mount the Volume
Mounts all filesystems mentioned in fstab, including the new EFS volume.
```bash
mount -a
```

## Step 8: Restore Data to New Mount
Copies all files and permissions from the backup directory back into the new mounted volume.
```bash
cp -rp /home/app/upload_backup/. /home/app/upload/
```

## Step 9: Verify Mount and Data
Lists the contents of the new mount to verify the data migration was successful.
```bash
ls -lh /home/app/upload
```

## Step 10: Archive Backup
Creates a compressed archive of the original data for long-term storage.
```bash
tar -czvf /home/app/upload_backup.tar.gz /home/app/upload_backup
```

## Step 11: Cleanup
Removes the temporary backup directory to free up local disk space.
```bash
rm -rf /home/app/upload_backup
```

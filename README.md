# EFS Mount Setup — Step-by-Step Guide

Amazon EFS integration for the application upload directory.

> ⚠️ Replace `EFS_FILESYSTEM_ID`, `AWS_REGION`, and paths below with your own values before running.

| # | Step | Command | Description |
|---|---|---|---|
| 1 | Install NFS Common Package | `apt install nfs-common` | Install the NFS client utilities required to mount NFS/EFS shares. |
| 2 | Reload Systemd Daemon | `systemctl daemon-reload` | Reload the systemd manager configuration to pick up any changes. |
| 3 | Backup Existing Upload Directory | `mv /home/app/upload /home/app/upload_backup` | Rename the existing upload directory to create a backup before mounting EFS. |
| 4 | Create New Upload Directory | `mkdir -p /home/app/upload` | Create a fresh upload directory that will serve as the EFS mount point. |
| 5 | Set Directory Ownership | `chown -R $USER:$USER /home/app/upload` | Assign ownership of the new upload directory to the current user. |
| 6 | Add EFS Entry to `/etc/fstab` | `EFS_FILESYSTEM_ID.efs.AWS_REGION.amazonaws.com:/ /home/app/upload nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev 0 0` | Add the Amazon EFS mount entry to `/etc/fstab` for persistent mounting on reboot. |
| 7 | Mount All Filesystems | `mount -a` | Mount all filesystems defined in `/etc/fstab`, including the newly added EFS share. |
| 8 | Restore Files from Backup | `cp -rp /home/app/upload_backup/. /home/app/upload/` | Copy all backed-up files into the newly mounted EFS directory, preserving permissions. |
| 9 | Verify Files in Upload Directory | `ls -lh /home/app/upload` | List the contents of the upload directory to confirm files were restored successfully. |
| 10 | Archive the Backup Directory | `tar -czvf /home/app/upload_backup.tar.gz /home/app/upload_backup` | Create a compressed archive of the backup directory for long-term storage. |
| 11 | Remove the Backup Directory | `rm -rf /home/app/upload_backup` | Delete the backup directory after confirming the archive has been created successfully. |

**Note:** Ensure Step 10 (archive) is verified before running Step 11 (delete backup). Run commands as root or with `sudo` where required.

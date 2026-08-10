# Storage Mount Setup Guides

Step-by-step runbooks for mounting network and cloud storage on Linux servers.

## Contents

| Doc | Description |
|---|---|
| [EFS_Mount_Setup_Guide.md](./EFS_Mount_Setup_Guide.md) | Mount an Amazon EFS filesystem via NFS, including backing up and restoring existing data on the mount point. |
| [NFS_Mount_Procedure.md](./NFS_Mount_Procedure.md) | General NFS client setup and EFS mount procedure — install NFS utilities, configure `/etc/fstab`, and migrate data to the new volume. |
| [AWS_S3_Mount_Setup_Using_Assume_Role.md](./AWS_S3_Mount_Setup_Using_Assume_Role.md) | Mount an S3 bucket as a local filesystem using `mount-s3`, authenticating via an assumed IAM role from EC2 instance metadata. |

## When to use which

- **Mounting an EFS volume** (NFS-backed, POSIX filesystem semantics) → use `EFS_Mount_Setup_Guide.md` or `NFS_Mount_Procedure.md` (they cover the same workflow — pick one as your source of truth, or keep both if they serve different teams/environments).
- **Mounting an S3 bucket** (object storage, not POSIX) → use `AWS_S3_Mount_Setup_Using_Assume_Role.md`.

> ⚠️ All commands in these guides use placeholder values (account IDs, filesystem IDs, bucket names, paths). Replace them with your own environment's values before running.

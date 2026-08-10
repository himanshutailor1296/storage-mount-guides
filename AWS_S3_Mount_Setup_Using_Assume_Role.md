# AWS S3 Mount Setup Using Assume Role

## 1. Create AWS CLI Config File

Open the AWS config file:
```bash
vi ~/.aws/config
```

Add the following profile configuration:
```ini
[profile s3-mount]
role_arn = arn:aws:iam::AWS_ACCOUNT_ID:role/YOUR_IAM_ROLE_NAME
credential_source = Ec2InstanceMetadata
region = us-east-1
```

Save and exit the file.

## 2. Test Assume Role Access

Run the following command to verify that the EC2 instance can assume the IAM role:
```bash
AWS_PROFILE=s3-mount aws sts get-caller-identity
```

**Expected Result:**
- Command should return Account, ARN, and UserId.
- The ARN should display the assumed role:
```
arn:aws:sts::AWS_ACCOUNT_ID:assumed-role/YOUR_IAM_ROLE_NAME/...
```

This confirms that the role assumption is working correctly in the target region.

## 3. Mount S3 Bucket

Create the mount directory if it does not already exist:
```bash
sudo mkdir -p /mnt/your-bucket-name
```

Mount the S3 bucket using `mount-s3`:
```bash
AWS_PROFILE=s3-mount mount-s3 your-bucket-name /mnt/your-bucket-name
```

## 4. Verify Mount

Check whether the bucket is mounted successfully:
```bash
mount | grep your-bucket-name
```
Or:
```bash
df -h | grep your-bucket-name
```

List bucket contents:
```bash
ls -ltr /mnt/your-bucket-name
```

## 5. Unmount S3 Bucket

To unmount the bucket:
```bash
sudo umount /mnt/your-bucket-name
```

## Troubleshooting

### Check Current Caller Identity
```bash
AWS_PROFILE=s3-mount aws sts get-caller-identity
```

### Verify Bucket Access
```bash
AWS_PROFILE=s3-mount aws s3 ls s3://your-bucket-name
```

### Common Issues

**AccessDenied** — Ensure the IAM role has:
- `s3:ListBucket`
- `s3:GetObject`
- `s3:PutObject`
- `s3:DeleteObject`

permissions on the bucket.

**`mount-s3` Command Not Found** — Install the `mount-s3` package before mounting.

**FUSE Errors** — Ensure FUSE is installed and loaded:
```bash
sudo apt install fuse3 -y
```
Verify:
```bash
lsmod | grep fuse
```

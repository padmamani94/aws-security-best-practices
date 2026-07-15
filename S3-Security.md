# Amazon S3 Security

## Best Practices

- Block Public Access
- Enable Versioning
- Enable Server-Side Encryption
- Use Bucket Policies carefully
- Enable Access Logging
- Enable MFA Delete for critical buckets
- Avoid storing secrets in S3

## AWS CLI

```bash
aws s3 ls

aws s3api get-bucket-policy --bucket my-bucket
```

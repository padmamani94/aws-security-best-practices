# IAM Best Practices

## Recommendations

- Enable Multi-Factor Authentication (MFA)
- Follow the Principle of Least Privilege
- Avoid using the Root User for daily tasks
- Create IAM Roles instead of sharing credentials
- Rotate access keys regularly
- Use IAM Groups to manage permissions
- Review IAM permissions periodically

## Example

Instead of attaching AdministratorAccess to every user:

Create a custom policy with only required permissions.

## Useful AWS CLI

```bash
aws iam list-users

aws iam list-roles

aws iam list-policies
```

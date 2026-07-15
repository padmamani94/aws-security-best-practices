# Security Groups

## Best Practices

- Allow only required ports
- Restrict SSH access to trusted IP addresses
- Avoid opening port 22 to 0.0.0.0/0
- Use separate Security Groups for different applications
- Remove unused rules

## Example

Web Server

Inbound

80

443

22 (Admin IP only)

# Security Group Checklist

Use this checklist to verify inbound access to Apache and Nginx.

## Inbound rules
- TCP 22 (SSH) from your IP only.
- TCP 80 (HTTP) from 0.0.0.0/0 for Apache.
- TCP 8080 (HTTP alt) from your IP or 0.0.0.0/0 for Nginx.

## Notes
- If your IP changes, update the SSH and 8080 rules.
- Keep 0.0.0.0/0 only if required.

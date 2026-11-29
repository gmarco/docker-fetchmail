# docker-fetchmail

Fetchmail container based on Alpine Linux. Fetchmail runs as its unprivileged
user; the container also includes OpenSSL and logrotate.

## Configuration and data

Mount a volume at `/data`. The startup script expects the Fetchmail
configuration at `/data/etc/fetchmailrc` and writes its log to
`/data/log/fetchmail.log`.

## Changelog

### 2026-11-29

- Updated the base image from Alpine 3.21 to Alpine 3.24 (currently resolving
  to Alpine 3.24.4).
- Verified the build with Alpine's Fetchmail 6.6.1 package.

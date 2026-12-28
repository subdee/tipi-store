# Stalwart

**An all-in-one mail and collaboration server.** One container receives and sends mail over SMTP, serves mailboxes over IMAP and JMAP, filters spam, signs outgoing mail with DKIM and is managed from a web admin console. This app follows the current 1.x release line.

## First start

1. Open the app and go to `/admin`.
2. Sign in as `admin` with the recovery admin password from the app settings.
3. Finish the setup wizard: it creates the configuration, your first domain and the real administrator account.

The recovery admin account keeps working for as long as the password is set in the app settings, so use a strong one.

## Ports

The web console is served through Runtipi. These mail ports are published on the host:

| Port | Use |
|---|---|
| 25 | SMTP, incoming mail from other servers |
| 465 | SMTP submission over TLS |
| 587 | SMTP submission with STARTTLS |
| 993 | IMAP over TLS |
| 4190 | ManageSieve |

Open the ones you need in your firewall. To receive mail, point an `MX` record for your domain at the mail hostname, and an `A` record for that hostname at this server. Mail cannot pass through an HTTP proxy or tunnel, so that record must resolve to the server's own address.

## Data

- `data/etc` holds the configuration (`/etc/stalwart`).
- `data/lib` holds the mail store (`/var/lib/stalwart`).

## Links

- [Documentation](https://stalw.art/docs/)
- [Source](https://github.com/stalwartlabs/stalwart)

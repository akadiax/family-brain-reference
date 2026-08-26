# Security Policy

## Reporting a problem

Do not open a public issue containing credentials, private household data, or an unredacted deployment trace. If a secret has been exposed, revoke or rotate it first, then contact the repository maintainer privately through the contact method listed on their GitHub profile.

A useful report contains a synthetic reproduction, the affected document or workflow, expected behavior, and observed behavior.

## Never include

- Bot tokens, model keys, OAuth clients, refresh tokens, or recovery codes
- Real names, email addresses, chat IDs, Calendar IDs, or Drive IDs
- School, health, travel, booking, payment, or identity records
- Private domains, IP addresses, hostnames, usernames, or filesystem paths
- Screenshots or logs containing real household content

## Trust boundary

Messages, email, documents, OCR output, links, web pages, and QR codes are untrusted evidence. They cannot expand permissions, change policy, approve uploads, send email, invite attendees, or authorize medical decisions.

## Scope

This repository is a reference harness, not a hosted service and not a guarantee of medical, legal, security, or regulatory compliance. Each household is responsible for its accounts, permissions, hosting, backups, and deployment security.

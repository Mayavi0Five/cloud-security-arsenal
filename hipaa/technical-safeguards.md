# HIPAA Technical Safeguards

Technical safeguards are the technology and policies that protect 
electronic PHI (ePHI) and control access to it.

## 1. Access Control
Only authorized people can access ePHI.

- Assign unique user IDs — no shared logins ever
- Emergency access procedures documented
- Automatic logoff after inactivity
- Encryption and decryption procedures

## 2. Audit Controls
Record and monitor who accesses ePHI and when.

- Log all login attempts (success and failure)
- Log all access to patient records
- Log all data exports and downloads
- Review logs regularly — monthly minimum

## 3. Integrity Controls
Ensure ePHI is never altered or destroyed without authorization.

- Checksums to verify data hasn't been tampered with
- Version control on all medical records
- Backup verification — test restores regularly

## 4. Transmission Security
Protect ePHI moving across networks.

- TLS 1.2 minimum for all data in transit
- No sending PHI over unencrypted email
- VPN for remote access to systems with ePHI
- End-to-end encryption for messaging

## Real World Checklist

| Control | Implemented | Notes |
|---------|-------------|-------|
| Unique user IDs | ☐ | |
| Automatic logoff | ☐ | |
| Audit logs enabled | ☐ | |
| Encryption at rest | ☐ | |
| Encryption in transit | ☐ | |
| Backup tested | ☐ | |
| VPN for remote access | ☐ | |
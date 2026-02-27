# 🔗 Go2My.Link Wiki

Welcome to the **Go2My.Link** developer wiki — the central knowledge base for the URL shortening platform by MWBM Partners Ltd.

## 📋 Quick Links

| Resource | Description |
| --- | --- |
| [Project Board](https://github.com/orgs/MWBMPartners/projects/4) | Track all issues and milestones |
| [README](https://github.com/MWBMPartners/Go2My.Link/blob/main/README.md) | Project overview and setup |
| [CHANGELOG](https://github.com/MWBMPartners/Go2My.Link/blob/main/CHANGELOG.md) | All notable changes |
| [PROJECT_STATUS](https://github.com/MWBMPartners/Go2My.Link/blob/main/PROJECT_STATUS.md) | Current build progress |
| [DEV_NOTES](https://github.com/MWBMPartners/Go2My.Link/blob/main/DEV_NOTES.md) | Architecture decisions and gotchas |

## 🏗️ Architecture

- [[Redirect Engine]] — Component B: URL resolution, UTM capture, destination forwarding
- [[Analytics]] — Click tracking, UTM parameters, third-party click IDs, privacy
- [[Email System]] — Multipart MIME email with AMP support
- [[Breach Response]] — Mass credential reset system
- [[Authentication]] — Auth engine, sessions, and forced password reset
- [[Organisations]] — Multi-tenancy, invitations, custom domains
- [[Compliance]] — DNT/GPC, cookie consent, data rights, legal documents
- [[Branding]] — Logo integration, BrandKit assets, landing pages

## 🔒 Security

- [[Security Audit Log]] — All security findings and fixes across audits

## 📊 Build Phases

| Phase | Version | Name | Status |
| --- | --- | --- | --- |
| 0 | v0.1.0 | Scaffolding | ✅ Complete |
| 1 | v0.2.0 | Database | ✅ Complete |
| 2 | v0.3.0 | PHP Framework | ✅ Complete |
| 3 | v0.4.0 | Core Product | ✅ Complete |
| 4 | v0.5.0 | User System: Auth & Dashboard | ✅ Complete |
| 5 | v0.6.0 | Organisation Management | ✅ Complete |
| 6 | v0.7.0 | Compliance, Legal & Pre-Launch | ✅ Complete |
| — | v1.0.0-rc | Pre-Release Candidate | ✅ Tagged |
| 7 | v1.1.0 | API & Analytics | ⏳ In Progress |
| 8 | v1.2.0 | LinksPage | 🔜 Planned |
| 9 | v1.3.0 | Advanced Redirects | 🔜 Planned |
| 10 | v1.4.0 | Advanced Auth (SIGNula) | 🔜 Planned |
| 11 | v1.5.0 | Payments (SIGNula) | 🔜 Planned |

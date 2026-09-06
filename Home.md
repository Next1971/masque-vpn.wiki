# MASQUE VPN Wiki

Welcome to the documentation hub for **MASQUE VPN** — an experimental,
self-hosted VPN based on QUIC, HTTP/3 `CONNECT-IP`, and mutual TLS (mTLS).

MASQUE VPN is designed for people who want to run their own VPN
infrastructure on a VPS and use native clients on supported platforms.
The project currently provides clients for Android, Android TV, and Windows.

> [!WARNING]
> MASQUE VPN is experimental software. Review the documentation, test in your
> own environment, and do not rely on it as the sole solution for critical
> connectivity or security requirements.

## Start here

- [Repository README](https://github.com/Next1971/masque-vpn#readme)  
  Project overview, current status, prerequisites, and quick-start information.

- [Releases](https://github.com/Next1971/masque-vpn/releases)  
  Published builds, release notes, and changelogs.

- [Issues](https://github.com/Next1971/masque-vpn/issues)  
  Bug reports, feature requests, and planned work.

- [Discussions](https://github.com/Next1971/masque-vpn/discussions)  
  Questions, feedback, deployment notes, and community discussion.

## Documentation in the repository

Implementation-specific, versioned, and release-sensitive documentation is
maintained with the code in the main repository. Use those documents as the
source of truth when deploying or upgrading MASQUE VPN.

- [Client applications](https://github.com/Next1971/masque-vpn/blob/main/docs/CLIENTS.md)  
  Platform support and notes for Android, Android TV, and Windows clients.

- [Censorship resistance](https://github.com/Next1971/masque-vpn/blob/main/docs/CENSORSHIP.md)  
  Reachability considerations, known limitations, and deployment context.

- [Roadmap](https://github.com/Next1971/masque-vpn/blob/main/docs/ROADMAP.md)  
  Planned work, priorities, and platform direction.

- [Benchmarks](https://github.com/Next1971/masque-vpn/tree/main/docs/benchmarks)  
  Performance-test material and supporting data, where available.

- [Security policy](https://github.com/Next1971/masque-vpn/blob/main/SECURITY.md)  
  Security-reporting process and project security guidance.

- [Contributing](https://github.com/Next1971/masque-vpn/blob/main/CONTRIBUTING.md)  
  Guidelines for issues, changes, and contributions.

## Wiki navigation

This Wiki focuses on durable conceptual and operational guidance. As pages are
added, use it to find answers to questions such as:

- How does MASQUE VPN use QUIC, HTTP/3, `CONNECT-IP`, and mTLS?
- What do I need to prepare before self-hosting a server?
- How do I configure a supported client?
- Which network conditions can prevent a connection from working?
- How should I collect information before opening a bug report?
- What security and operational responsibilities remain with the VPS owner?
## Wiki navigation

- [Getting Started](Getting-Started)  
  What you need before deployment and where to find the current setup instructions.

- [Architecture](Architecture)  
  How MASQUE VPN combines QUIC, HTTP/3 `CONNECT-IP`, and mTLS.

- [Troubleshooting](Troubleshooting)  
  A first-pass checklist for reachability, UDP, certificates, clients, and logs.

- [Security Model](Security-Model)  
  Trust boundaries, credential handling, VPS-owner responsibilities, and limitations.

- [FAQ](FAQ)  
  Short answers to common deployment and project-scope questions.

For implementation-specific instructions, supported-client details, release notes,
and exact configuration formats, use the versioned documentation in the
[main repository](https://github.com/Next1971/masque-vpn/tree/main/docs).

## Project status

MASQUE VPN is under active development. Features, supported platforms,
configuration formats, and deployment procedures may change between releases.

Before opening an issue, please:

1. Check the [latest release](https://github.com/Next1971/masque-vpn/releases/latest).
2. Review
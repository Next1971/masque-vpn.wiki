# Getting Started

This page explains how to approach a first MASQUE VPN deployment and where to
find the current, version-specific setup instructions.

MASQUE VPN is a self-hosted VPN project built around QUIC, HTTP/3 `CONNECT-IP`,
and mutual TLS (mTLS). You run the server infrastructure yourself and connect
with a supported client application.

> [!WARNING]
> MASQUE VPN is experimental software. Test it in your own environment before
> relying on it for important connectivity or security use cases.

## What you need

Before starting, make sure you have:

- A VPS or server that you control.
- Administrative access to that server.
- A network path that permits the server traffic required by the current setup.
- A supported client platform: Android, Android TV, or Windows.
- Time to test from the networks where you expect to use the service.

The server owner is responsible for the VPS provider, firewall configuration,
DNS configuration where applicable, credentials, software updates, and
operational security.

## Choose the current release

Always begin with the latest published release and its release notes:

- [Latest release](https://github.com/Next1971/masque-vpn/releases/latest)
- [All releases](https://github.com/Next1971/masque-vpn/releases)
- [Project README](https://github.com/Next1971/masque-vpn#readme)

Releases may change supported platforms, installation procedures, client
behavior, configuration formats, or known limitations. Do not assume that
instructions from an older build still apply to the current version.

## First deployment path

Use this sequence for a clean first deployment:

1. Read the [README](https://github.com/Next1971/masque-vpn#readme) and choose
   the release you intend to deploy.
2. Prepare a VPS and confirm that you can administer its firewall and network
   configuration.
3. Install and configure the server by following the versioned instructions in
   the repository and the selected release.
4. Install a supported client application.
5. Follow the [client documentation](https://github.com/Next1971/masque-vpn/blob/main/docs/CLIENTS.md)
   for your platform.
6. Import or configure the client credentials using a secure transfer method.
7. Test a connection from a network you control.
8. Verify basic reachability, DNS behavior, and the traffic path that matters
   for your own use case.
9. Keep the server and client versions recorded so that future troubleshooting
   starts with accurate information.

## Platform support

Current project materials cover these client platforms:

| Platform | Documentation |
|---|---|
| Android | [Client applications](https://github.com/Next1971/masque-vpn/blob/main/docs/CLIENTS.md) |
| Android TV | [Client applications](https://github.com/Next1971/masque-vpn/blob/main/docs/CLIENTS.md) |
| Windows | [Client applications](https://github.com/Next1971/masque-vpn/blob/main/docs/CLIENTS.md) |

For exact installation steps, compatibility notes, and current client-specific
limitations, refer to the versioned client documentation rather than this Wiki
page.

## Network and reachability

A successful local test does not guarantee that the service will work from
every network. Reachability can be affected by factors such as:

- VPS-provider network policy and firewall rules.
- Local-network or mobile-operator filtering.
- Availability and treatment of UDP traffic.
- DNS resolution and routing behavior.
- Network address translation, captive portals, or restrictive Wi-Fi.
- Region-specific filtering and traffic-management policies.

The current client default is TUN MTU 1369, selected as a conservative interim
value from the available multi-network testing. See [MTU Testing](MTU-Testing)
for the current matrix, methodology, and limits of that recommendation.

Read the [censorship resistance documentation](https://github.com/Next1971/masque-vpn/blob/main/docs/CENSORSHIP.md)
before treating a deployment as suitable for a restrictive network environment.

## Keep credentials private

Client credentials and private keys are security-sensitive.

- Do not publish them in issues, discussions, screenshots, logs, or commits.
- Transfer them only through a channel you trust.
- Use distinct credentials when separate devices or users need separate access.
- Replace credentials if you suspect that a device, backup, or transfer channel
  has been compromised.
- Review the [security policy](https://github.com/Next1971/masque-vpn/blob/main/SECURITY.md)
  before reporting a potential vulnerability.

## If something does not work

Start with these checks:

1. Confirm the client and server versions.
2. Confirm that the server is running and the relevant firewall rules are in
   place.
3. Verify that you are using the intended endpoint and current client
   credentials.
4. Test from another network when possible.
5. Review the release notes and repository documentation for known changes.
6. Search existing [issues](https://github.com/Next1971/masque-vpn/issues) and
   [discussions](https://github.com/Next1971/masque-vpn/discussions).
7. If you open a report, include non-sensitive version information, client
   platform, server environment, network context, observed behavior, and
   sanitized logs.

See [Troubleshooting](Troubleshooting) for the Wiki troubleshooting checklist.

## Next steps

- [Architecture](Architecture) — understand the role of QUIC, HTTP/3,
  `CONNECT-IP`, and mTLS.
- [Security Model](Security-Model) — understand trust boundaries and your
  operational responsibilities.
- [Troubleshooting](Troubleshooting) — diagnose common deployment and
  connectivity problems.
- [FAQ](FAQ) — read short answers to common questions.
- [Repository documentation](https://github.com/Next1971/masque-vpn/tree/main/docs)
  — use the source of truth for implementation-specific instructions.
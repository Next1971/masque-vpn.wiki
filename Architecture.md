# Architecture

MASQUE VPN is an experimental, self-hosted IP VPN. You run a Linux server on your VPS, maintain a private certificate authority, and issue a separate client profile for each device.

This page describes the v2.1.0 architecture. Exact commands and configuration formats belong in the versioned documentation beside the code.

## 1. High-level design

The clients capture IP packets through the operating system's VPN interface and pass them to a shared Go core. The core carries those packets to the server using CONNECT-IP.

The server forwards tunnel traffic through its Linux networking stack and out through the VPS.

```text
Applications
    |
OS routing / VPN interface
    |
Shared Go client core
    |
    +-- HTTP/3 CONNECT-IP over QUIC / UDP --+
    |                                      |
    +-- HTTP/2 CONNECT-IP over TLS / TCP ---+
                                           |
                                  MASQUE server
                                           |
                                    Linux TUN
                                           |
                                  Forwarding / NAT
                                           |
                                  VPS WAN / Internet
```

Traffic exits at the VPS. This is not a public VPN service, an anonymity network, or a multi-hop system.

## 2. Two transports, one VPN model

The v2.1.0 server listens on UDP and TCP using the same port number.

| Transport | Role | VPN authentication |
|---|---|---|
| HTTP/3 over QUIC / UDP | Normal tunnel transport
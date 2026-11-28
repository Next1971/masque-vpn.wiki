# Troubleshooting

Diagnose the connection in layers: server process, network reachability, authentication, tunnel routing, and application traffic.

Record the client version, server version, platform, selected transport, and MTU before changing settings.

## 1. Check the server

For a systemd installation:

```bash
systemctl status masque.service --no-pager
journalctl -u masque -n 100 --no-pager
```

Check the configured port on both transports. Replace 4433 below with your actual port:

```bash
ss -ulnp | grep ':4433'
ss -tlnp | grep ':4433'
```

For Docker, inspect the container status and logs:

```bash
docker compose -f server/docker-compose.yml ps
docker logs --tail 100 masque
```

A local listener does not prove that packets can pass the provider's firewall.

## 2. Test UDP and TCP separately

On Android, Android TV, or Windows v2.2.0:

1. Try UDP only.
2. Disconnect.
3. Try TCP only.
4. Keep the same profile, network, and MTU during the comparison.

| Result | Next checks |
|---|---|
| Neither works | Server address, port, listeners, both firewalls, credentials |
| TCP works, UDP fails | UDP firewall rules, network filtering, QUIC path conditions |
| UDP works, TCP fails | TCP listener, TCP firewall rules, compatible server version |
| Both connect but traffic fails | Forwarding, NAT, routes, DNS, MTU |

Do not conclude that UDP is blocked solely because an application transfer stalls. MTU, packet loss, and server routing can produce similar symptoms.

## 3. A browser shows a page, but the VPN fails

This can be expected with the v2.1.0 server.

The TCP listener serves an HTML page to browsers and connections without a valid client certificate. VPN access still requires a valid client certificate and an HTTP/2 CONNECT-IP request.

Check:

- The profile belongs to this server's CA.
- The client certificate and private key match.
- The certificate has not expired.
- The client CN is not blocked.
- The client actually supports TCP CONNECT-IP.

The private-CA browser warning does not mean that the VPN client should disable server verification.

Keep `insecure = false`.

## 4. Certificate or server-name errors

Verify:

- The configured server identity matches the certificate SAN.
- The profile contains the correct CA.
- The client credentials were issued under that CA.
- Device and server clocks are correct.
- Certificate validity dates are current.
- No CA or certificate was accidentally replaced during an update.

Changing an external port does not change the certificate's server identity.

Do not regenerate the CA as a first troubleshooting step: existing devices trust the original CA.

## 5. Connected, but no internet

Check the server's:

- IP forwarding.
- Tunnel interface and addresses.
- WAN interface used by NAT rules.
- IPv4 NAT and firewall rules.
- Advertised routes.
- DNS reachability.

If IPv6 is enabled, check IPv6 forwarding, routes, WAN connectivity, and NAT/firewall rules separately.

Use a unique profile for each device. Reusing an identity across simultaneous devices can complicate session and return-path behavior.

## 6. Slow transfers or applications that stall

1. Return the client MTU to 1340.
2. Compare UDP only and TCP only.
3. Test a smaller MTU if large transfers stall.
4. Check server load and the network path.
5. Inspect the UDP buffer ceilings:

```bash
sysctl net.core.rmem_max net.core.wmem_max
```

The reference deployment uses 67108864 bytes for each ceiling. See the server guide before changing system settings.

A low ping does not guarantee high throughput. QUIC ping is smoothed QUIC RTT; a TCP-session ping is not the same metric.

See [[MTU Testing]].

## 7. Android reconnect or background failures

- Allow the requested battery-optimization exemption.
- Check OEM background restrictions.
- Retest after Wi-Fi/mobile-data changes.
- Record whether the VPN service remained alive.
- Check whether the failure affects UDP, TCP, or both.

The application's optional kill switch depends on the service lifecycle. For OS-level blocking, configure and test Android Always-on VPN / Block connections without VPN.

Do not assume every OEM implements background behavior identically.

## 8. Windows-specific checks

| Symptom | Check |
|---|---|
| Service unavailable | `MasqueVpn` in `services.msc` |
| Missing Wintun | `wintun.dll` beside the service executable |
| Access denied in standalone console | Run the standalone console elevated |
| Closing the window leaves VPN connected | Expected; use Disconnect |
| No useful GUI error | Inspect the service log |

Service log:

```text
%ProgramData%\MASQUE\masque-svc.log
```

Normal GUI operation does not require elevation after installation.

## 9. iOS-specific checks

- Use a physical device for VPN testing.
- Confirm the installed TestFlight build has not expired.
- Use the current iOS 2.1.1 TestFlight build for UDP/TCP support; iOS 2.2.0 ships by 7 December 2026.
- Confirm VPN configuration permission was granted.
- Import a fresh device-specific profile if the stored one is wrong.

The old iOS 1.7 build is UDP-only. Its historical expiry date does not describe the current build.

## 10. Revoked or blocked client

The server reads its CN denylist at startup. Check:

```text
/opt/masque/blocked_cns
```

Also check any `tls.blocked_cns` configuration.

A restart is required after changing the startup-read denylist and interrupts active sessions. Blocking a CN does not delete certificate files and is not a PKI CRL.

## Reporting a bug

Include:

- Client/server versions and installation method.
- OS/device.
- Transport and MTU.
- Reproduction steps.
- Whether UDP and TCP differ.
- Relevant timestamps and sanitized logs.

Never attach private keys, real profiles, QR credentials, signing material, or passwords.

Use [Issues](https://github.com/Next1971/masque-vpn/issues) for reproducible bugs. Follow the [security policy](https://github.com/Next1971/masque-vpn/blob/main/SECURITY.md) for vulnerabilities.
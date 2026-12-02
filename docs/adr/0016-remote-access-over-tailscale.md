# 16. Reaching the box away from home, over Tailscale

Status: accepted, not built

## Context

SSH, the MCP server and the dashboard are reachable from my home network only, by design, and no router ports are forwarded. That keeps the box off the internet, but it means I cannot reach it, or use Claude's finance and notes tools, when I am away from home. The Telegram bot and every scheduled job keep working, because they only make outbound calls.

Two things made this more pressing. I want access from my parents' place, and the box's address has changed twice in a month. The MCP port is published on the box's LAN address, so each change broke it until I edited `.env`.

## Decision

- Join the box and my own devices to a Tailscale network. Nothing is opened on the router.
- Only SSH (22) and the MCP port (3000) are reachable over the tailnet. The dashboard stays on `127.0.0.1` and is reached through an SSH tunnel, as now.
- The box is tagged `tag:homelab`. A grant lets my own devices reach that tag on those two ports and nothing else. Grants deny by default, so every other pair of devices is refused. The exact policy is written and tested in the admin console before the box joins.
- SSH moves to keys only, tested from a second terminal before password login is switched off.
- The account that owns the tailnet uses multi-factor authentication.
- Tailscale is installed from its official apt repository by hand, not with a piped install script.
- The MCP server is reached with `tailscale serve` in front of a port published on `127.0.0.1` only (option A below).

## The MCP path: option A chosen

- **A. `tailscale serve` in front of a localhost-only MCP port.** The MCP port is published on `127.0.0.1` only, and Tailscale serves it on the tailnet name. **Chosen.** It removes the dependence on the LAN address, which fixes the problem that broke it twice, and it can add TLS, which closes the plain-HTTP limit in R1. The cost is more moving parts and a certificate for the machine name, whose name appears in public certificate logs. I have not tried it, so the first build step is a small test on the box, and I fall back to B if it does not work.
- **B. A second port binding on the Tailscale address.** Not chosen, kept as the fallback. Simple, but the bind fails if the Tailscale interface is not up when Docker starts, which is the same failure as the changed address.
- **C. Publish on all interfaces and rely on the firewall.** Not chosen. The smallest change, and it gives up the second layer that binding to one address gives.

## Alternatives I did not take

- **Opening SSH on the router.** The box holds bank data and still allows SSH passwords, and it would be visible to the whole internet.
- **Tailscale SSH.** It replaces my keys with Tailscale identity for logins. That puts one more thing between me and the box, and I want my own keys to remain the check.
- **A subnet router or exit node.** More reach than I need.
- **Doing nothing.** Fine if I never need to reach the box away from home. I do.

## Consequences

- The Tailscale account becomes a way in. If someone took it over, they could reach the box on two ports, behind SSH keys and the MCP token. The grant, MFA and keys-only SSH are what limit that.
- Tailscale's own documentation says it installs its own firewall rules that bypass ufw, and I found nothing about how a Docker-published port behaves on its interface. I will test that from a second tailnet device and from the open internet before I rely on it.
- A tagged device's key expiry is off by default, which matters while I am away. I will check it in the admin console and not assume it.
- Tailscale updates will not arrive by themselves unless I add its repository to the allowed origins, the same trap as Mint's security updates. I will either add it or update by hand and record which.
- Tailscale sees which of my devices talk to each other and when. I am relying on its own description that the contents are encrypted between devices.
- With option A the MCP server is no longer reachable on the LAN address at all. At home I use the tailnet name too, so the LAN path for MCP goes away, and SSH on the LAN stays. The Claude config entry changes to the tailnet name.
- The LAN path for SSH keeps working when Tailscale is down, and the other way round.
- `tailscaled` runs as root on the box. I accept that, and I keep it updated.

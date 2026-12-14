# Seni Rajapaksha

Network and infrastructure support in Toronto. CCNA 200-301 (December 2026).

I work Tier 2/3 support at North York General Hospital, a 24/7 clinical environment, and I run the infrastructure side of The Ikigai Project, a small web and IT studio. I like finding out why something is broken, fixing it, and writing it down so the next person doesn't have to.

## What I'm building now

- **[homelab-k3s](https://github.com/Seniii-r/homelab-k3s):** a 3-node highly available k3s cluster on Dell hardware (embedded etcd, kube-vip, MetalLB, Traefik). Next up: Tailscale subnet routing for remote access with no open router ports, and a write-up on how Tailscale gets through NAT on my network. Every phase is documented as a step-by-step guide with design decisions and troubleshooting notes.
- **Learning:** WireGuard, NAT traversal (STUN, hole punching, DERP), reading Go, and packet analysis with tcpdump and Wireshark.

## Featured

| Project | What it shows |
|---|---|
| [homelab-k3s](https://github.com/Seniii-r/homelab-k3s) | HA Kubernetes on bare metal, LAN addressing, remote access design, written documentation |
| [over-the-wire](https://github.com/Seniii-r/over-the-wire) | Linux and networking fundamentals through the Bandit wargame: SSH keys, nc, openssl s_client, nmap |
| [sewitt-fitness-dep](https://github.com/Seniii-r/sewitt-fitness-dep) | A client site in production: Next.js, Sanity CMS, Resend email with signed and idempotent webhooks, PostHog |

## Other work (private repos)

- **The Ikigai Project:** support and escalations for our AI social-post SaaS app (about 10 customers). I review and merge our developer's CI/CD changes.
- Client sites moved to Vercel with Sanity CMS, and a receipt HTML-to-PDF generator running on an Oracle Cloud VM.

## Toolbox

- **Networking:** TCP/IP, VLANs, DHCP, DNS, routing, Extreme and Aruba, Wireshark, Nmap, Tailscale
- **Infrastructure:** Kubernetes (k3s), Linux (Ubuntu Server), Azure, AWS (Solutions Architect in progress), Vercel, Supabase
- **Scripting:** Bash, PowerShell, TypeScript
- **Certifications:** CCNA 200-301, ITIL 4 Foundation

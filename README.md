# Home Server

A self-hosted Ubuntu server that I built and use every day for photo backup, file storage and secure remote access.

**Status:** core setup running since November 2026. Backups and local AI models are next.

## Hardware

| Part | Details |
|---|---|
| CPU | Intel Core i9-13900HK |
| RAM | 64 GB |
| Graphics | Integrated Intel Iris Xe |
| System disk | 256 GB SSD |
| Data disk | 1 TB HDD |
| OS | Ubuntu 26.04 LTS |

## What it runs

| Service | Purpose |
|---|---|
| Immich | Self-hosted photo library and phone backup |
| Samba | Network drive for my laptop |
| Cloudflare Tunnel | Publishes services without opening router ports |
| Cloudflare Access | Email-code login in front of browser-based SSH |
| Tailscale | Private access from my own devices |

Immich runs in Docker as four containers: server, machine learning, PostgreSQL and Redis.

## How it is accessed

```mermaid
flowchart LR
    Phone[Phone or browser] --> CF[Cloudflare Tunnel]
    CF --> Immich
    Laptop --> TS[Tailscale or home network]
    TS --> Samba
    Browser[Any browser] --> Access[Cloudflare Access]
    Access --> SSH
```

## Security

- UFW firewall blocks incoming traffic except Tailscale and Samba on the home network
- SSH key login from my laptop
- Email one-time code required before browser-based SSH
- Automatic security updates

## Problems I solved

**The server's IP address kept changing.** On Wi-Fi it got a new address after each reboot, which broke SSH. I routed SSH through Cloudflare with `cloudflared` as a proxy command, so connections no longer depend on the IP.

**Adding a firewall without locking myself out.** UFW allows only Tailscale and local Samba. The Cloudflare services keep working because `cloudflared` connects outward from inside the server.

## Roadmap

- [ ] Nightly versioned backups to a second disk with Restic
- [ ] Local AI models with Ollama and Open WebUI, with speed measurements
- [ ] Uptime Kuma for service alerts
- [ ] Portainer for managing containers

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zianet-banner-dark.png">
    <img src="assets/zianet-banner-light.png" alt="ZiaNET" width="640">
  </picture>
</p>

## Hi, I'm Chris 👋

**Network & Infrastructure Engineer** in Kansas City. I keep networks fast, servers boring, and outages short.

By day I work on infrastructure at a financial technology company, after years as a network engineer there. After hours I run a homelab
the same way I'd run production: monitored, redundant, and managed as code. The best place to break something is at
home.

### What I work with

- **Networking:** routing and switching, firewalls and VPN, DNS
- **Systems:** Linux, Docker, Proxmox
- **Automation:** Terraform, Git and GitHub Actions
- **Observability:** Prometheus, Grafana, Loki, Alertmanager

### The homelab

- A Proxmox cluster running more than a dozen servers, behind an OPNsense firewall with six VLANs
- Redundant DNS (CoreDNS + dnsdist) with a floating VIP and automatic failover
- Traefik + CrowdSec + Authentik at the edge, plus Cloudflare Tunnels
- Prometheus, Grafana and Loki watching everything, with alerts to my phone
- Everything is config in git: merge to `main` and every host deploys itself within 15 minutes
- My websites are served from it too, with automatic failover to a cloud standby

### Elsewhere

- 🌐 [chrishasley.com](https://www.chrishasley.com): about me
- 🔧 [Fixed By Chris](https://www.fixedbychris.com): IT help for small businesses and individuals around Kansas City
- 📻 [ab0pj.com](https://www.ab0pj.com): licensed amateur radio operator (AB0PJ) and SKYWARN storm spotter
- 💼 [LinkedIn](https://www.linkedin.com/in/chrishasley-fbc)

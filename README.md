# Hi, I'm Szymon 👋

I'm an SRE / DevOps person from Poland 🇵🇱. Most of my time goes into Linux (mostly RHEL and Ubuntu): scripting, Ansible automation and fleet management with Red Hat Satellite. The rest is Windows update management (Winget, Microsoft Endpoint Configuration Manager), CI/CD pipelines and a homelab that keeps growing no matter what I tell myself.

I got here in stages. In 2018 it was a React + Node shop app; during my studies at WSEI it was a lot of C# and .NET; at some point building the app became less interesting than everything around it, so the pipelines, containers and network took over. These days I'm deep into Terraform, Ansible, Docker Swarm and Cloudflare, and I still write TypeScript for the front ends I build.

## What I work with

[![App side stack](https://skillicons.dev/icons?i=cs,ts,js,react,bun,nodejs,flutter,dart,firebase,supabase&perline=10)](https://skillicons.dev)
[![Infra stack](https://skillicons.dev/icons?i=docker,terraform,ansible,githubactions,linux,redhat,ubuntu,bash,powershell,cloudflare,aws,grafana,prometheus&perline=13)](https://skillicons.dev)

- Linux: RHEL and Ubuntu, Red Hat Satellite, Bash scripting, Ansible automation
- Windows: PowerShell (Winget, SCCM), Active Directory, everyday admin tasks
- Infra / CI/CD: Docker (incl. Swarm), Terraform, GitHub Actions, Cloudflare, Traefik, HAProxy, Prometheus, Grafana, nginx
- AWS: Bash automation, WorkSpaces
- App side: TypeScript, React, Bun, Node.js, C# / ASP.NET Core, Flutter / Dart, Firebase, PostgreSQL, SQL Server, Supabase

## Projects

### 🔒 HomeLab
My homelab: a Raspberry Pi at home plus a Docker Swarm cluster on Oracle Cloud. It's all provisioned as code with Terraform and Ansible, including the swarm secrets mirrored from Bitwarden. HAProxy and Traefik take care of traffic, Cloudflare Tunnel with WARP is the way in from outside, Pocket-ID runs SSO, Prometheus, Grafana and Uptime Kuma keep watch, and backups land in OCI Object Storage.

`Terraform` `Ansible` `Docker Swarm` `Cloudflare` `Traefik` `Prometheus` `Grafana`

### [DevOps-CI-CD-Sample](https://github.com/Ghornon/DevOps-CI-CD-Sample)
A demo of the whole deployment path: a containerized Bun + React + PostgreSQL app, images published to GHCR by GitHub Actions, Azure infra in Terraform, servers configured with Ansible, health checks wired in.

`Docker` `GitHub Actions` `Terraform` `Ansible` `Azure` `PostgreSQL`

### [ResumeApp](https://github.com/Ghornon/ResumeApp)
A free resume builder, open source under GPLv3: React 18, TypeScript, MUI, Zustand, PDF preview and import, Firebase for auth and storage. Live at [resumeapp-eeb25.web.app](https://resumeapp-eeb25.web.app).

`React` `TypeScript` `Firebase` `MUI`

## GitHub stats

[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Ghornon&layout=compact&theme=dark&hide_border=true&count_private=true)](https://github.com/Ghornon?tab=repositories)

## Contact

LinkedIn: [@szymon-guzik](https://www.linkedin.com/in/szymon-guzik/)

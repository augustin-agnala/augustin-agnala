### Augustin Agnala · Ingénieur DevOps, Cloud et Infrastructure

Automatisation d'infrastructure, plateformes de virtualisation, CI/CD et exploitation de services en production.

- **Bull SAS** : plateforme virtuelle de qualification du stockage, qui remplace des bancs de test physiques et crée, mesure et détruit jusqu'à 100 VM sans intervention (XCP-ng, Terraform, Ansible, cloud-init, fio).
- **CTO de CVif**, SaaS en production : architecture, CI/CD, sauvegardes, observabilité (Next.js, PostgreSQL, Docker, GitLab CI).
- **Plateforme auto-hébergée** : serveur Linux d'environ 90 conteneurs derrière Traefik, GitLab CI, sauvegardes chiffrées et plan de reprise testé.
- Formé au cycle ingénieur de l'ESEO (Bac+5), option Cloud, Système et Sécurité.

**Portfolio : [augustin.shattergoat.com](https://augustin.shattergoat.com)** · [LinkedIn](https://www.linkedin.com/in/augustin-agnala)

> **English.** DevOps, Cloud and Infrastructure engineer (ESEO, France): test platform automation (up to 100 VMs per run on XCP-ng at Bull), a self-hosted Docker platform with CI/CD and tested disaster recovery, and technical lead of a SaaS in production.

---

#### Projets

**Expérience professionnelle**

| Projet | En bref | Outils |
|---|---|---|
| [bull-storage-qualification](https://github.com/augustin-agnala/bull-storage-qualification) | Bull SAS : qualification du stockage XCP-ng, jusqu'à 100 VM créées, mesurées et détruites par campagne | XCP-ng, Terraform, Ansible, cloud-init, iPXE, fio |
| [cvif-saas-architecture](https://github.com/augustin-agnala/cvif-saas-architecture) | CVif, SaaS en production dont je suis CTO : architecture, CI/CD, sauvegardes, observabilité | Docker, GitLab CI, PostgreSQL, Traefik, SOPS |
| [agence-togo-digital-stage](https://github.com/augustin-agnala/agence-togo-digital-stage) | Agence Togo Digital : VPN IPsec entre trois organismes publics, LDAP/SSSD, Jenkins | strongSwan, LDAP, SSSD, Jenkins, Locust |

**Infrastructure, cloud et réseau**

| Projet | En bref | Outils |
|---|---|---|
| [homelab](https://github.com/augustin-agnala/homelab) | Plateforme auto-hébergée : environ 90 conteneurs derrière Traefik, sauvegarde et reprise, incidents réels | Docker Compose, Traefik, GitLab CI, Prometheus, restic |
| [opennebula-cloud-infrastructure](https://github.com/augustin-agnala/opennebula-cloud-infrastructure) | Cloud privé OpenNebula en haute disponibilité, déployé par AWX ; chef de projet d'une équipe d'ingénieurs | OpenNebula, Ansible, AWX, KVM, Open vSwitch, NFS |
| [eseo-teaching-cloud](https://github.com/augustin-agnala/eseo-teaching-cloud) | Plateforme de VM à la demande pour l'enseignement : portail, VLAN, Galera + HAProxy, supervision ; chef de projet | Ansible, Vagrant, OPNsense, Galera, Zabbix |
| [network-security-lab](https://github.com/augustin-agnala/network-security-lab) | Lab réseau et sécurité : quatre VLAN derrière OPNsense, règles versionnées, scénarios d'attaque et de défense | KVM, libvirt, OPNsense, Open vSwitch, Kali |
| [kubernetes-wordpress-nfs](https://github.com/augustin-agnala/kubernetes-wordpress-nfs) | WordPress trois tiers sur kubeadm avec stockage NFS statique ou dynamique | Kubernetes, Kustomize, NFS, Docker |
| [gitlab-cicd-pipeline](https://github.com/augustin-agnala/gitlab-cicd-pipeline) | Chaîne CI/CD complète : tests, porte qualité, scan d'image, déploiement Terraform | GitLab CI, SonarQube, Trivy, Terraform, Flask |
| [vagrant-packer-nginx-infra](https://github.com/augustin-agnala/vagrant-packer-nginx-infra) | Hébergement décrit en code : box Packer, VM Vagrant, reverse proxy HTTPS | Packer, Vagrant, Nginx, MariaDB, Bash |
| [soc-ia](https://github.com/augustin-agnala/soc-ia) | SOC maison : socle Docker Swarm trois nœuds et CI/CD ; la suite reste au stade du cahier des charges | Docker Swarm, GitLab CI, iptables |

**Développement et IA**

| Projet | En bref | Outils |
|---|---|---|
| [vigie-overview](https://github.com/augustin-agnala/vigie-overview) | Plateforme de trading automatisé pilotée par l'IA : architecture et garde-fous (sans la stratégie) | Docker, PostgreSQL, FastAPI, agents IA |
| [claude-cerveau](https://github.com/augustin-agnala/claude-cerveau) | Mémoire persistante de Claude Code partagée entre deux machines | Python, Bash, systemd, sshfs, Obsidian |
| [ia-minecraft](https://github.com/augustin-agnala/ia-minecraft) | Prototype d'agent Minecraft : cerveau asyncio, corps mineflayer | Python, asyncio, WebSocket, Node.js |

#### Outils

**Automatisation et IaC** : Terraform, Ansible, AWX, cloud-init, Packer, Vagrant
**Virtualisation et cloud** : XCP-ng, OpenNebula, KVM/libvirt, OpenStack, AWS, Azure, Google Cloud
**Conteneurs et CI/CD** : Docker, Compose, Kubernetes, Swarm, GitLab CI, Jenkins, SonarQube, Trivy
**Réseau et sécurité** : VLAN, OPNsense, Open vSwitch, VPN IKEv2/IPsec, LDAP/SSSD, Keycloak, PKI
**Stockage et supervision** : NFS, iSCSI, ZFS/TrueNAS, fio, Prometheus, Grafana, Zabbix, Graylog
**Langages** : Bash, Python, SQL ; notions de PHP, Java, TypeScript

Code de ces dépôts écrit avec l'aide d'outils d'IA, utilisés au quotidien et pilotés : architecture, choix techniques, relecture et tests restent de mon fait.

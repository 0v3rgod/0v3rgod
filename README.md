# 0v3rgod

Estudante de Ciência da Computação. Foco em infraestrutura Linux, segurança ofensiva/defensiva, automação e áudio profissional.

## Infra SPOOK (repositórios canônicos)

| Componente | Repositório | Papel |
|------------|-------------|-------|
| App Android | [spook-android](https://github.com/0v3rgod/spook-android) | Cliente principal (PentestLink): chat, tasks, IA, reader, scans, finance, pad |
| Relay | [spook-relay](https://github.com/0v3rgod/spook-relay) | Fonte da verdade em nuvem: chat/tasks/mídia/relatórios/livros/pad/finance + IA — Umbrel (primário) e Oracle (reserva) |
| Servidor Arch | [spook-server](https://github.com/0v3rgod/spook-server) | Bridge IA, scans/comandos, overlay GTK4, relatórios DOCX, pareamento |

Esses três são o caminho de produção. `spook-server-android` é o hub Android experimental (não instalado no aparelho atual); `spook-relay-old` e `spook-proxy` são repositórios privados de legado/histórico.

## Outros projetos

| Repo | Descrição | Stack |
|------|-----------|-------|
| [specter](https://github.com/0v3rgod/specter) | **SPECTER** — DAW/estação de áudio Linux sobre o motor do Ardour (PipeWire, JACK, ALSA, Carla) | C++, Meson, GTK4, PipeWire |
| [neo4j-metal-music-recommender](https://github.com/0v3rgod/neo4j-metal-music-recommender) | Recomendador musical em grafo: 84 bandas de metalcore/deathcore, subgênero como nó e recomendações por travessia de caminhos | Neo4j, Cypher, Docker, Python |
| [medusa-bruteforce-lab](https://github.com/0v3rgod/medusa-bruteforce-lab) | Laboratório de força bruta com Kali + Medusa (FTP, DVWA, SMB) | Kali Linux, Metasploitable, Medusa |
| [dio-agent-seguranca](https://github.com/0v3rgod/dio-agent-seguranca) | Especialização em análise de vulnerabilidades: skill, knowledge e laboratório de SQL Injection | Python, segurança |
| [suricata-ssh-bruteforce](https://github.com/0v3rgod/suricata-ssh-bruteforce) | Regra Suricata para detectar força bruta SSH (lab VirtualBox Linux → Windows 11) | Suricata, rede |
| [obsidian-backup-scripts](https://github.com/0v3rgod/obsidian-backup-scripts) | Backup automatizado do vault Obsidian do Arch para o Umbrel (rsync + SSH + systemd timer) | Bash, rsync, systemd |

## Habilidades

- **Linux**: Arch (instalação, manutenção, systemd, recovery GRUB/initramfs), Tailscale, rclone, SSH hardening
- **Segurança**: Nmap, Hydra, John the Ripper, Hashcat, Suricata (regra custom SSH brute-force), laboratório VirtualBox
- **Desenvolvimento**: Python (Flask, Socket.IO, async), Kotlin (Compose, Room, KSP), C++ (Meson, GTK4, libardour), Bash
- **Áudio**: PipeWire, JACK, ALSA, Ardour, Carla, LV2
- **Cloud**: Oracle Always Free (VM Micro), GitHub Actions, rclone/Drive sync

## Contato

- GitHub: [github.com/0v3rgod](https://github.com/0v3rgod)
- Issues e discussões nos repositórios são o canal preferido.

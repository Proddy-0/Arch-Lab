# Arch-Lab

Laboratório de estudos do **Proddyt Labs**: instalação e configuração do
Arch Linux com Hyprland, aprendendo o porquê de cada peça.

## Ambiente

| Item | Valor |
|---|---|
| Hipervisor | VMware Workstation Pro (Windows 11) |
| VM | 8 vCPU · 16 GB RAM · NVMe 40 GB · UEFI · rede NAT |
| Boot | systemd-boot |
| Disco | GPT: ESP 512M (FAT32, /boot) + ext4 (/) |
| Hostname / usuário | archvm / aysll |
| Snapshots | vazia → base-limpa |

## Estrutura

```
notas/        uma nota por aula ou lab (NN-tema.md)
evidencias/   prints e saídas de comando (AAAA-MM-DD-codigo-descricao.ext)
dotfiles/     configurações (a partir do Módulo 5)
```

## Módulos

| # | Tema | Status |
|---|---|---|
| 0 | Higiene da VM e pacman | em andamento |
| 1 | Fundamentos Wayland | — |
| 2 | Portais, polkit, áudio, fontes | — |
| 3 | Interface | — |
| 4 | Login e sessão | — |
| 5 | Dotfiles no git | — |
| 6 | Arch avançado + chefão (consertar o boot) | — |
| 7 | Migração pra máquina física e GPU | — |

## Regras do laboratório

- Toda tarefa tem **evidência**: o que eu vi, não o enunciado.
- Sempre `pacman -Syu`, nunca `pacman -Sy pacote`.
- Snapshot antes de qualquer mudança grande.
- Linha de base: **201 pacotes** antes de qualquer interface gráfica.

# 00 · pacman como ferramenta de pesquisa

## A regra que eu uso pra lembrar
-S = Sync (conversa com o catálogo dos repositórios)
-Q = Query (consulta o que está instalado na minha máquina)

## Comandos
| Comando | Pra que serve (minhas palavras) |
|---|---|
| pacman -Ss termo | buscar no catálogo dos repositórios (acha até o que não está instalado) |
| pacman -Si pkg | ficha completa do pacote no repositório |
| pacman -Qi pkg | ficha de pacotes instalados |
| pacman -Ql pkg | listar os arquivos que o pacote colocou no disco |
| pacman -Q | listar os pacotes instalados (usei pra contar os 201) |
| pacman -Qo /caminho | diz qual pacote é dono deste arquivo |
| pacman -Sp pkg | mostra tudo o que seria baixado, sem instalar nada |
| pacman -Qdt | lista dependências órfãs (ninguém precisa mais delas) |
| pactree -s pkg | árvore de dependências usando o catálogo (funciona sem instalar) |
| pactree -ru pkg | lista de quem depende do pacote (-r), sem repetição (-u) |

## Exemplo: networkmanager
Comando: `pacman -Qi networkmanager` (versão 1.58.1-3, 18,09 MiB)

- **Depends On** (3 da saída): wpa_supplicant, curl, systemd-libs
  → wpa_supplicant: o NM é o gerente (escolhe a rede, guarda senha, DHCP),
    mas quem faz a autenticação Wi-Fi (WPA2/WPA3) com o roteador é o
    wpa_supplicant. Alternativa: iwd (aparece nos opcionais).
- **Optional Deps** (1): dnsmasq: connection sharing
  → não foi instalado: o pacman marca [instalado] ao lado dos opcionais
    que já estão na máquina, e o dnsmasq não tem a marca.
  (já instalados: iptables, nftables, polkit)
- **Required By:** Nenhum
  (mas é opcional para: open-vm-tools)
- **Install Reason:** Instalado explicitamente
  → eu pedi pelo nome (no pacstrap). A outra opção é "instalado como
    dependência": o pacman trouxe porque outro pacote precisava. Se
    ninguém mais precisar, vira órfão (pacman -Qdt).

## O que eu descobri na D2
- `pactree -r glibc | wc -l` = 657 linhas, mas `pactree -ru` = 171 pacotes.
  Por quê: a árvore repete um pacote a cada caminho até a glibc;
  o -u lista cada pacote uma vez só.
- Partial upgrade: os programas esperam uma versão da glibc e o sistema
  tem outra. Como ~85% dos pacotes (170 de 201) dependem dela, quase tudo
  para de abrir, inclusive o pacman.
- Depois de atualizar o pacote `linux`: os módulos do kernel antigo somem
  de /usr/lib/modules e o kernel em execução fica sem eles → reiniciar.
  Antes do reboot: uname -r = 7.3.8 / depois: 7.3.9.

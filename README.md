# Instalar Podman v6.2.1 e podman-compose (Rootless) no Ubuntu 24.04.1 LTS

Guia prático para instalar o **Podman v6.2.1** (via binário estático upstream) e o **`podman-compose`** em modo *rootless* no Ubuntu 24.04.1 LTS, incluindo configuração de `subuid`/`subgid`, AppArmor e delegação de `cpuset` no `systemd`.

> **Aviso de segurança:** O Passo 3 baixa um pacote estático mantido por terceiro (`mgoltzsche/podman-static`). Em ambientes de produção, valide o SHA-256 antes de copiar os binários para `/usr/local`.

## Pré-requisitos

- Ubuntu 24.04.1 LTS (`amd64` / `x86_64`) com `systemd` e `cgroup v2`.
- Usuário não-root com privilégios `sudo` (ex.: `usrubuntu`).
- Acesso à internet para download de pacotes e imagens.

---

## Configuração de Rede (IP Fixo)

### Identificar as configurações de rede

```bash
clear && 
ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
```

### Aplicar a configuração para IP Fixo

```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak.$(date +%Y%m%d%H%M%S)
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 192.168.0.26/24
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses:
          - 192.168.0.1
EOF
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```
> Será necessário fazer uma nova conexão

---

## Realizando a instalação do Podman

### Passo 1 – Diagnóstico inicial

```bash
clear && 
RED='\033[0;31m'
NC='\033[0m'

whoami
id
cat /etc/os-release
uname -m
command -v podman || echo -e "${RED}podman não encontrado${NC}"
command -v podman-compose || echo -e "${RED}podman-compose não encontrado${NC}"
getent group podman || echo -e "${RED}grupo podman não encontrado${NC}"
```

### Passo 2 – Instalar dependências básicas

```bash
clear && 
echo "=== 1. Atualizando índices ==="
sudo apt-get update -y

echo "=== 2. Instalando dependências ==="
sudo apt-get install -y curl jq slirp4netns fuse-overlayfs uidmap

echo "=== 3. Verificando instalação ==="
command -v curl && curl --version | head -1
command -v jq && jq --version
command -v slirp4netns || echo "slirp4netns não encontrado"
command -v fuse-overlayfs || echo "fuse-overlayfs não encontrado"
command -v newuidmap || echo "newuidmap não encontrado"
```

### Passo 3 – Instalar o binário estático do Podman v6.2.1

```bash
clear && 
echo "=== 1. Baixando tarball do Podman ==="
wget --timeout=60 --tries=3 -q -O /tmp/podman-static.tar.gz "https://github.com/mgoltzsche/podman-static/releases/download/v6.2.1/podman-linux-amd64.tar.gz"

echo "=== 2. Extraindo e instalando árvore completa em /usr/local ==="
TMP_EXTRACT=$(mktemp -d)
tar -xzf /tmp/podman-static.tar.gz -C "$TMP_EXTRACT"
SRC="$TMP_EXTRACT/podman-linux-amd64"

sudo cp -a "$SRC/usr/local/bin/." /usr/local/bin/
sudo cp -a "$SRC/usr/local/lib/podman/." /usr/local/lib/podman/
sudo cp -a "$SRC/usr/local/libexec/podman/." /usr/local/libexec/podman/ 2>/dev/null || sudo mkdir -p /usr/local/libexec/podman && sudo cp -a "$SRC/usr/local/libexec/podman/." /usr/local/libexec/podman/
sudo cp -a "$SRC/usr/local/share/." /usr/local/share/
sudo cp -a "$SRC/etc/containers/." /etc/containers/
sudo cp -a "$SRC/usr/local/lib/systemd/." /usr/local/lib/systemd/

echo "=== 3. Limpando temporários ==="
rm -rf "$TMP_EXTRACT" /tmp/podman-static.tar.gz

echo "=== 4. Versão instalada ==="
podman --version
```
> Verificação: `podman --version` deve exibir `podman version 6.2.1`.

### Passo 4 – Configurar modo rootless para o usuário

```bash
clear &&
USUARIO=$(whoami) # <-- ajuste se necessário

echo "=== 1. Configurando subuid/subgid ==="
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USUARIO"

echo "=== 2. Habilitando linger ==="
sudo loginctl enable-linger "$USUARIO"

echo "=== 3. Aumentando limite de namespaces de usuário ==="
echo 'user.max_user_namespaces=28633' | sudo tee /etc/sysctl.d/99-podman-rootless.conf
sudo sysctl --system

echo "=== 4. Desabilitando restrição AppArmor de namespaces (obrigatório no Ubuntu 24.04) ==="
echo 'kernel.apparmor_restrict_unprivileged_userns=0' | sudo tee /etc/sysctl.d/99-podman-apparmor.conf
sudo sysctl --system

echo "=== 5. Verificando subuid/subgid ==="
grep "$USUARIO" /etc/subuid /etc/subgid
```
> Verificação: `grep "^${USUARIO}:" /etc/subuid /etc/subgid` deve retornar os intervalos mapeados e `sysctl kernel.apparmor_restrict_unprivileged_userns` deve retornar 0.

### Passo 5 – Validar binários essenciais e teste rootless

```bash
clear &&
echo "=== Validando binários essenciais ==="
for b in podman conmon runc crun fuse-overlayfs fusermount3 passt aardvark-dns catatonit netavark rootlessport; do
  FOUND=""
  for p in /usr/local/bin/$b /usr/local/lib/podman/$b /usr/local/libexec/podman/$b; do
    [ -x "$p" ] && FOUND="$p" && break
  done
  if [ -n "$FOUND" ]; then
    echo "OK: $b ->$FOUND"
  else
    echo "FALTA: $b"
  fi
done

echo ""
echo "=== Versão do Podman ==="
podman --version

echo ""
echo "=== teste de execução do container ==="
set +H
GREEN='\033[0;32m'
NC='\033[0m'

podman run --rm docker.io/library/hello-world:latest 2>&1 | grep -E 'Hello from Docker!' | while IFS= read -r linha; do
  echo -e "${GREEN}${linha}${NC}"
done
```
> Verificação: todos os binários devem aparecer como `OK` e o contêiner hello-world deve finalizar com saída `Hello from Docker!`.

### Passo 6 – Instalar o podman-compose (Python, via pipx)

```bash
clear &&
echo "=== 1. Instalando pipx via apt ==="
sudo apt-get update -y
sudo apt-get install -y pipx

echo "=== 2. Garantindo que ~/.local/bin está no PATH ==="
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
pipx ensurepath

echo "=== 3. Instalando podman-compose via pipx ==="
pipx install podman-compose

echo "=== 4. Validando ==="
podman-compose --version
```
> Ao executar `podman-compose --version` deve retornar a versão instalada.

### Passo 7 – Delegar cgroup cpuset no systemd (necessário para limites de CPU/cpuset no compose)

```bash
clear &&
USUARIO=$(whoami)  # <-- ajuste se necessário
UID_USUARIO=$(id -u "$USUARIO")

echo "=== 1. Criando override do systemd ==="
sudo mkdir -p "/etc/systemd/system/user@${UID_USUARIO}.service.d"
printf '[Service]\nDelegate=cpu cpuset memory io\n' | sudo tee "/etc/systemd/system/user@${UID_USUARIO}.service.d/delegate.conf"

echo "=== 2. Recarregando o systemd ==="
sudo systemctl daemon-reload
```
> OBRIGATÓRIO: é necessário fazer logout e login novamente para que a delegação entre em vigor no cgroup do usuário.

Verificação (após novo login):
```bash
clear &&
USUARIO=$(whoami) # <-- ajuste se necessário
UID_USUARIO=$(id -u "$USUARIO")
cat /sys/fs/cgroup/user.slice/user-${UID_USUARIO}.slice/user@${UID_USUARIO}.service/cgroup.controllers
```
> Deverá retornar: `cpuset`, `cpu`, `io`, `memory` e `pids`.

### Passo 8 – Validação final

```bash
clear &&
echo "=== Resumo final ==="
echo "Usuário: $(whoami) (UID $(id -u))"
echo "Podman: $(podman --version)"
echo "Rootless: $(podman info --format '{{.Host.Security.Rootless}}')"
echo "podman-compose: $(podman-compose --version)"
echo "subuid: $(grep $(whoami) /etc/subuid)"
echo "subgid: $(grep $(whoami) /etc/subgid)"
echo "linger: $(loginctl show-user $(whoami) | grep Linger)"
echo "sysctl namespaces: $(sysctl user.max_user_namespaces | awk -F= '{print $2}')"
echo "sysctl apparmor: $(sysctl kernel.apparmor_restrict_unprivileged_userns | awk -F= '{print $2}')"
echo "cgroup controllers: $(cat /sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers)"
```

## Passo 9 – Permitir portas abaixo de 1024 para o Podman rootless (opcional)

> **⚠️ Aviso antes de executar:** este comando altera a configuração do kernel do Ubuntu para permitir que usuários não-root abram portas privilegiadas (abaixo de 1024, como a 80 do HTTP). Isso reduz ligeiramente a restrição de segurança do sistema. Use apenas se realmente precisar expor a porta 80 diretamente no host sem usar `sudo`. Se for expor porta 8080 (ou outra acima de 1024) no host e redirecionar para a 80 dentro do container, **pule este passo**.

```bash
echo "=== 1. Permitindo portas abaixo de 1024 para usuário não root ==="
printf '%s\n' 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-podman-rootless-ports.conf
sudo sysctl -p /etc/sysctl.d/99-podman-rootless-ports.conf

echo "=== 2. Verificando valor aplicado ==="
sysctl net.ipv4.ip_unprivileged_port_start
```
### O que este comando fez e qual a finalidade

- **O que fez:** criou o arquivo `/etc/sysctl.d/99-podman-rootless-ports.conf` com o valor `net.ipv4.ip_unprivileged_port_start=80` e aplicou imediatamente no kernel via `sysctl -p`.
- **Finalidade:** permite que o Podman rodando em modo rootless (usuário `siladm`, sem privilégios de administrador) faça bind na porta 80 do host. Sem isso, apenas processos root podem usar portas abaixo de 1024, e o Podman rootless falharia ao tentar mapear `0.0.0.0:80:80`.
- **Quando usar:** somente se seu `docker-compose` / `podman-compose` precisar expor a porta 80 diretamente no servidor (ex: `ports: - "80:80"`). Se você usa `8080:80` (porta alta no host, porta 80 dentro do container), não é necessário.

# Validação Final – Podman Rootless no Ubuntu 24.04 LTS

Este trecho é uma espécie de "exame de saúde" da instalação. Ele não altera nada no sistema; apenas lê as configurações e mostra na tela se tudo foi configurado corretamente.

## O que cada linha verifica

| Item | O que significa em linguagem simples |
|------|--------------------------------------|
| **Usuário** | Mostra quem você é no sistema e seu número de identificação (UID). O Podman rootless roda sob esse usuário, sem precisar de senha de administrador para cada comando. |
| **Podman** | Confirma que o programa principal foi instalado e qual versão está ativa. |
| **Rootless** | Deve responder `true`. Isso significa que o Podman está rodando sem privilégios de root (administrador), o que é mais seguro. |
| **podman-compose** | Confirma que a ferramenta para subir vários containers de uma vez (compose) está instalada e funcionando. |
| **subuid / subgid** | São ranges de IDs reservados para o seu usuário. Sem eles, o modo rootless não consegue mapear usuários dentro dos containers. |
| **linger** | Deve mostrar `Linger=yes`. Isso permite que seus containers continuem rodando mesmo depois que você fecha a sessão ou desliga o computador. |
| **sysctl namespaces** | Limite de quantos containers isolados o sistema permite criar no seu usuário. O valor `28633` é o recomendado para não travar. |
| **sysctl apparmor** | Deve mostrar `0`. No Ubuntu 24.04, uma proteção do AppArmor bloqueia containers rootless por padrão; desativamos isso (`0`) para permitir. |
| **cgroup controllers** | Lista quais recursos o sistema permite controlar nos seus containers (CPU, memória, limite de processos, etc.). Deve incluir `cpuset`, `cpu`, `memory`, `io` e `pids` para que limites de CPU e memória funcionem. |

## O que esperar como resultado

Se tudo estiver correto, você verá versões instaladas, `true` no rootless, `Linger=yes`, `0` no apparmor e `cpuset cpu io memory pids` nos controllers. Isso significa que o ambiente está pronto para rodar containers com segurança e sem precisar de senha de root.

## Se algo estiver diferente ou faltar

Quer dizer que alguma etapa anterior não foi concluída corretamente. Nesse caso, vale a pena revisar os passos de instalação e configuração antes de tentar rodar containers.

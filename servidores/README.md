# Servidores

No ar desde 19/12/2026, num container Linux só para isto (Debian 13, 2 núcleos, 2 GB de RAM, 16 GB de disco, Docker),
com endereço fixo na rede de casa. Os exemplos abaixo usam `192.168.1.50` e `mdm.exemplo.lan` no lugar dos endereços reais.
Chaves, senhas e `.env` reais nunca entram aqui.

Acesso só pela rede de casa e pela VPN (Tailscale); **nenhuma porta aberta no roteador**. O túnel da Cloudflare para o
console do MDM (decisão de 17/12) fica para quando houver domínio.

## `rustdesk/` — servidor RustDesk próprio

- Imagem `rustdesk/rustdesk-server:1.1.16`, `hbbs` (ID) + `hbbr` (relay), `network_mode: host`.
- `ENCRYPTED_ONLY=1`: só aceita cliente que tenha a chave pública do servidor.
- A chave é criada na primeira partida em `./data/id_ed25519.pub`. Ela vai no app (Configurações → ID/Relay server →
  Key); a privada (`id_ed25519`) fica só no servidor.
- Portas: 21115/tcp, 21116/tcp+udp (ID), 21117/tcp (relay). As 21118–21119 (cliente web) abrem, mas não são usadas.
- No app: ID server = `192.168.1.50`, Relay server vazio (usa o mesmo endereço), Key = conteúdo do `.pub`.

## `headwind/` — Headwind MDM Community

- Baseado no [hmdm-docker](https://github.com/h-mdm/hmdm-docker) 0.1.9 (Headwind 5.41.1, agente 6.40), com três
  mudanças:
  - sem certbot e com `PROTOCOL=http` na 8080: o HTTPS fica com o proxy reverso da casa (Caddy com certificado interno);
  - PostgreSQL 16 sem porta publicada (o original publica a 5432);
  - `LOCAL_IP` vazio: com `BASE_DOMAIN` com porta, o script de entrada grava uma linha errada no `/etc/hosts`.
- `cp env.example .env`, trocar `SQL_PASS` e `SHARED_SECRET` por valores aleatórios, `docker compose up -d`. A primeira
  partida leva ~35 s (baixa o `.war` e cria o banco).
- Primeiro login: `admin` / `admin`, e o Headwind **obriga a trocar a senha** na hora.
- `BASE_DOMAIN` é o endereço que vai no QR de cadastro. Agora é o IP da rede de casa; com o túnel, passa a ser o domínio
  (mudar e subir uma vez com `FORCE_RECONFIGURE=true`, depois voltar para vazio).
- Portas: 8080/tcp (painel e API dos celulares), 31000/tcp (push MQTT para os celulares).
- MQTT: o agente pronto (baixado do próprio servidor) é recusado pelo MQTT com a autenticação ligada ("Not authorized").
  Desligar em `volumes/hmdm-config/ROOT.xml`: `<Parameter name="mqtt.auth" value="0"/>` e reiniciar o container. Com isso
  os comandos chegam em segundos ([teste P](../testes/2026-12-19-conexao-servidor-e-mdm.md)); sem isso, só pela consulta
  HTTP (`pushOptions` = `polling`, até ~1 min). A porta 31000 só deve ser alcançável de casa ou pela VPN. **Subir com
  `FORCE_RECONFIGURE=true` refaz o `ROOT.xml` e volta `mqtt.auth` para 1.**

## Monitoramento e backup

- Monitores no Uptime Kuma: HTTP do painel do Headwind e as portas 21116 e 21117.
- O container entra no backup diário do Proxmox (banco e chave do RustDesk vão junto).

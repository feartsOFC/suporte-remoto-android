# Conectividade do suporte remoto — celular da avó

Complemento ao [plano de ação](plano-de-acao.md). Registra como o celular dela (fora da rede de casa) alcança os serviços do homelab, e as descobertas sobre acesso sem aprovação e testes em Android 16.

Atualizado em 17/12/2026.

---

## 1. Resumo da decisão (proposta, ainda não aprovada)

| Serviço | Caminho | Abre porta no roteador? | Peça extra no celular dela? |
|---|---|---|---|
| Headwind MDM | Cloudflare Tunnel (HTTPS) | Não | Não |
| RustDesk (servidor próprio) | Portas abertas + DDNS | Sim: TCP 21115–21117 e UDP 21116 | Não |

- Princípio: **o MDM não pode depender do mesmo caminho que pode quebrar**. Se o RustDesk ou a VPN falharem, o MDM continua alcançando o aparelho e pode reinstalar/reconfigurar o que for preciso.
- Pré-requisito: **não estar atrás de CGNAT** (ver seção 4). Se estiver, o RustDesk precisa ir por Tailscale ou pelos servidores públicos do RustDesk.

---

## 2. Opções de acesso avaliadas

### 2.1 Tailscale no celular dela

**Vantagens**

- Nenhuma porta aberta; nada do homelab exposto à internet.
- Funciona mesmo com CGNAT.

**Desvantagens**

- Mais um app no aparelho dela, que precisa ficar sempre ativo. Se cair, MDM e RustDesk ficam sem acesso juntos.

**Pontos de falha conhecidos** *(conhecimento geral, não verificado nesta pesquisa)*

- Expiração da chave do dispositivo → desativar a expiração para o aparelho dela no painel do Tailscale.
- App encerrado pelo sistema → configurar como "VPN sempre ativa" do Android (normalmente imposto pelo MDM como Device Owner).
- **Não** ativar "bloquear conexões sem VPN": se o Tailscale falhar, ela fica sem internet.

### 2.2 Abrir portas no roteador

**Melhora:** o celular só precisa dos apps do MDM e do RustDesk; nada de VPN no aparelho.

**Desloca o risco para a rede de casa** *(conhecimento geral, não verificado nesta pesquisa)*:

| Ponto | Problema | Mitigação |
|---|---|---|
| CGNAT | Abrir portas não funciona | Só túnel ou VPN |
| IP dinâmico | IP muda e o celular perde o endereço | DDNS |
| Provedor | Pode bloquear portas ou trocar o IP sem aviso | Testar de fora, pelo 4G |
| Roteador | Reset ou troca apaga os redirecionamentos | Documentar as regras |
| Segurança | Serviços expostos recebem varreduras e tentativas de invasão | Atualizações, HTTPS, expor só o necessário |

### 2.3 Cloudflare Tunnel

- Para HTTPS (o MDM): não abre porta, funciona com CGNAT, acompanha mudança de IP e não expõe o IP de casa. A peça extra (`cloudflared`) fica no homelab, não no celular dela.
- **Não serve para o RustDesk**, que usa conexões TCP/UDP diretas.

### 2.4 Servidores públicos do RustDesk

- Dispensa servidor próprio, portas e VPN.
- Custo: menos privacidade e menos controle da infraestrutura.

---

## 3. Portas necessárias (se abrir no roteador)

| Serviço | Porta | Protocolo | Função | Necessária? |
|---|---|---|---|---|
| RustDesk `hbbs` | 21115 | TCP | Teste de NAT e status online | Sim |
| RustDesk `hbbs` | 21116 | TCP + UDP | Registro do aparelho e início da conexão | Sim |
| RustDesk `hbbr` | 21117 | TCP | Relay da sessão | Sim |
| RustDesk | 21118 / 21119 | TCP | Cliente web (WebSocket) | Não |
| Headwind MDM | 443 | TCP | Console e API (via proxy reverso com HTTPS) | Sim, se não usar túnel |
| Headwind MDM | 31000 | TCP | Push via MQTT | Opcional |

- Sem a porta 31000, o agente do Headwind passa a usar *long-polling* via HTTP. Os comandos podem chegar com algum atraso (quanto, não verificado).
- Configurar o servidor RustDesk para aceitar **apenas conexões criptografadas** com a sua chave (`ENCRYPTED_ONLY=1`).

---

## 4. Verificação de CGNAT (fazer primeiro)

1. Ver o IP da WAN na página do roteador.
2. Ver o IP público em um site de "qual meu IP".
3. **Iguais** → sem CGNAT; abrir portas funciona.
4. **Diferentes** → atrás de CGNAT; usar Cloudflare Tunnel para o MDM e Tailscale ou servidor público para o RustDesk.

**Resultado (17/12/2026): sem CGNAT.**

| Teste | Resultado |
|---|---|
| IP da WAN pedido ao roteador (NAT-PMP) | Igual ao IP visto de fora |
| IP visto de fora (3 serviços de "qual meu IP") | Os três iguais à WAN |
| Traceroute | Primeiro salto depois do roteador numa faixa 10.x: rede interna do provedor, não NAT (falso positivo comum em cabo) |
| STUN em 3 servidores | Mesmo IP e porta externa nos três: NAT tipo cone |

- O IP continua **dinâmico** (contrato residencial). Pelo histórico do speedtest de casa, ficou o mesmo por 7 semanas e só mudou quando o roteador foi trocado. Se abrir portas, usar DDNS.
- O provedor pode passar a usar CGNAT a qualquer momento: repetir este teste se algo parar de funcionar.

---

## 5. Acesso sem aprovação (sem ela aceitar)

### Confirmado

- A partir do Android 14, toda sessão de compartilhamento de tela mostra um pedido de consentimento. O A27 5G vem com Android 16.
- Com Headwind Community + RustDesk (gratuitos), o aceite a cada sessão continua obrigatório.
- O acesso sem aprovação em Samsung passa pelo **Knox**, via ferramentas pagas:
  - **TeamViewer Host**: só controla Samsung com Knox; desde o Android 15 exige configurar o Knox Service Plugin por um MDM, com o nome do pacote do TeamViewer.
  - **AirDroid Business**: autorização silenciosa como Device Owner ou via Knox Service Plugin (produto empresarial pago).
  - **Headwind Premium**: acesso remoto sem consentimento para quiosques; até onde evita o aviso depende do cadastro como Device Owner e da versão do Android — confirmar com o Headwind por modelo.

### Riscos / não verificado

- A Samsung descontinuou o recurso de controle remoto do Knox SDK; o acesso sem supervisão pode não ser confiável. **Testar antes de pagar.**
- O comando ADB que liberava a gravação de tela sem toque tem relato de 2020 (Android 11); não se espera que funcione no A27.

### Observações

- Muitos problemas não precisam da tela: com o Headwind como Device Owner, dá para instalar, atualizar e remover apps sem ela tocar em nada.
- Acesso à tela sem aprovação é uma permissão grande: explicar e obter o consentimento dela antes.

---

## 6. Testes em Android 16

| Opção | Android 16 | One UI / Modo fácil | Knox | Observação |
|---|---|---|---|---|
| A51 atual (Android 13) | Não | Sim | Sim | Bom para ensaiar servidores, cadastro por QR e RustDesk |
| A51 com ROM customizada (LineageOS 23 etc.) | Sim | Não | Não (queimado) | Exige desbloquear bootloader; builds não oficiais |
| Emulador Android 16 (Android Studio) | Sim | Não | Não | Gratuito, sem risco |
| Samsung Remote Test Lab | Sim | Sim | — | Gratuito, aparelhos Galaxy reais pelo navegador; cadastro como Device Owner provavelmente não é possível (não verificado) |
| Galaxy A27 5G (aparelho dela) | Sim | Sim | Sim | Validação final, antes da entrega |

**Sugestão:** ensaiar o fluxo no A51 com Android 13, observar o Android 16 no emulador ou no Remote Test Lab e fazer a validação final no A27. ROM customizada no A51 só faz sentido depois, para o uso como painel do homelab.

---

## 7. Pendências

- [x] Verificar CGNAT (seção 4): feito em 17/12/2026, ver abaixo.
- [ ] Decidir: Cloudflare Tunnel para o MDM.
- [ ] Decidir: RustDesk por portas abertas, Tailscale ou servidor público (testar na Fase 1).
- [ ] Se abrir portas: configurar DDNS e documentar as regras do roteador.
- [ ] Só se o suporte assistido não bastar: testar TeamViewer Host ou AirDroid Business no A27 antes de pagar.

---

## Fontes

- [RustDesk — Self-host (portas)](https://rustdesk.com/docs/en/self-host/)
- [RustDesk — controle remoto de Android e iOS](https://rustdesk.com/blog/rustdesk-remote-control-android-ios)
- [Headwind MDM — arquitetura MQTT (DeepWiki)](https://deepwiki.com/h-mdm/hmdm-server/11.1-mqtt-architecture-and-configuration)
- [Headwind MDM — issue #63, MQTT porta 31000](https://github.com/h-mdm/hmdm-server/issues/63)
- [Headwind Remote](https://websrv.h-mdm.com/)
- [GitHub — remote_android_device_support (Android 14+ e consentimento)](https://github.com/yensencc/remote_android_device_support)
- [TeamViewer — Android Host](https://www.teamviewer.com/en-us/global/support/knowledge-base/teamviewer-classic/mobile/android/android-host/)
- [TeamViewer — fabricantes suportados](https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-classic/mobile/android/supported-manufacturers-for-remotely-controlling-android-devices/)
- [TeamViewer Community — prompt no Android 15](https://community.teamviewer.com/English/discussion/141639/disable-confirmation-prompt-on-mobile-device-when-connecting-remotely)
- [TeamViewer Community — Host app e ADB appops](https://community.teamviewer.com/English/discussion/105147/have-to-allow-each-time-with-host-app)
- [IBM Support — Knox Service Plugin e TeamViewer](https://www.ibm.com/support/pages/node/7249565)
- [AirDroid — Samsung unattended access](https://www.airdroid.com/samsung-solution/remote-debugging-samsung-devices/)
- [Hexnode — ferramentas de acesso remoto Android 2026](https://www.hexnode.com/blogs/android-remote-access-tools/)
- [XDA — ROMs para Galaxy A51](https://xdaforums.com/f/samsung-galaxy-a51-roms-kernels-recoveries-ot.9859/)
- [Samsung Developers — Remote Test Lab](https://developer.samsung.com/remotetestlab)

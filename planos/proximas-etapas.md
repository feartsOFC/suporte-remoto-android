# Próximas etapas — 17/12/2026 (atualizado em 20/12/2026)

Ordem combinada depois dos testes no emulador ([resultado](../testes/2026-12-17-emulador-android16-rustdesk.md)).

## 1. Conexão remota de verdade no emulador
- [x] Conectar no emulador Android 16 (19/12: de um segundo emulador, que fez o papel do celular do técnico).
- [x] Senha permanente: entrar **sem ninguém aceitar** no celular (19/12, [teste H](../testes/2026-12-19-conexao-servidor-e-mdm.md)).
- [x] Religar a captura de longe depois de atualizar o RustDesk (o ponto fraco do teste de 17/12). 19/12: abrir o app não
      religa; o Headwind religa sem reiniciar com um `runCommand` ([teste O](../testes/2026-12-19-conexao-servidor-e-mdm.md)).
- [x] Emulador horas ligado alternando a rede, para ver se o serviço cai. 19/12: 4 h completas na 2ª rodada, serviço de pé
      nas 49 medições e o técnico entrou nas 4 conexões ([teste L](../testes/2026-12-19-conexao-servidor-e-mdm.md)).

## 2. Servidores em casa
- [x] RustDesk próprio (hbbs + hbbr, `ENCRYPTED_ONLY=1`) no ar (19/12); os emuladores já usam ele ([teste M](../testes/2026-12-19-conexao-servidor-e-mdm.md)).
      Relay testado em 20/12 ([teste Q](../testes/2026-12-19-conexao-servidor-e-mdm.md)). Falta: acesso de fora pelo Tailscale.
- [x] Headwind MDM Community em container próprio (19/12); emulador limpo cadastrado como Device Owner
      ([teste N](../testes/2026-12-19-conexao-servidor-e-mdm.md)). Cadastro por QR fica para o A51.
      Comandos pelo MQTT em ~5 s com a autenticação do MQTT desligada ([teste P](../testes/2026-12-19-conexao-servidor-e-mdm.md)).
- [ ] Domínio para o Cloudflare Tunnel do console do Headwind (não precisa ser comprado na Cloudflare: Registro.br
      `.com.br` ~R$ 40/ano com CPF e DNS apontado para a Cloudflare). **Decisão de compra pendente.**

## 3. Prova de conceito no Galaxy A51 (Samsung, Android 13)
- [ ] Repetir o que funcionou no emulador: appops `PROJECT_MEDIA`, "Start on boot", acessibilidade.
- [ ] Ver o efeito do One UI: otimização de bateria, Modo fácil, Bloqueio automático.
- [ ] Headwind como Device Owner por QR — **exige apagar o A51** (confirmar antes).
- [ ] Tailscale sempre ligado pela configuração gerenciada.
- [ ] Plano B: Samsung Find e Google Encontre meu dispositivo.

## 4. Versão v0.1.0 do repositório
- [ ] Sai quando a estrutura estiver completa (por enquanto as entradas ficam em `[Não lançado]`).

## 5. Galaxy A27 5G (Android 16, One UI 8.5)
- [ ] Repetir todos os testes no aparelho dela.
- [ ] Seguir as fases 3 e 4 do [plano](plano-de-acao.md) até a entrega (v1.0.0).

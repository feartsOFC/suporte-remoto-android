# Próximas etapas — 17/12/2026

Ordem combinada depois dos testes no emulador ([resultado](../testes/2026-12-17-emulador-android16-rustdesk.md)).

## 1. Conexão remota de verdade no emulador
- [ ] Instalar o cliente RustDesk no PC Windows e conectar no emulador Android 16.
- [ ] Senha permanente: entrar **sem ninguém aceitar** no celular.
- [ ] Religar a captura de longe depois de atualizar o RustDesk (o ponto fraco do teste de 17/12).
- [ ] Emulador horas ligado alternando a rede, para ver se o serviço cai.

## 2. Servidores em casa
- [ ] RustDesk próprio (hbbs + hbbr, `ENCRYPTED_ONLY=1`), acessado pelo Tailscale; hoje o teste usa os servidores públicos.
- [ ] Headwind MDM Community em container próprio.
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

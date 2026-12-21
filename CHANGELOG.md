# Changelog

Formato: `## [x.y.z] — DD/MM/AAAA`, mais nova em cima. A primeira versão (v0.1.0) sai quando a estrutura estiver completa.

## [Não lançado]

### Novo
- Plano de ação por fases (Headwind MDM + RustDesk, prova de conceito no Galaxy A51, Galaxy A27 5G como aparelho final).
- Conectividade: opções de acesso, portas, acesso sem aprovação, testes em Android 16.
- Verificação de CGNAT feita em 17/12/2026: sem CGNAT, IP dinâmico mas estável.
- Diagrama da arquitetura; pastas `testes/` e `servidores/` reservadas.
- Pesquisa de 17/12/2026 sobre confiabilidade no Android 16 (acesso sem aceite, Knox, Headwind, RustDesk, Tailscale).
- Decisões de 17/12/2026: PIN + digital, tudo em casa primeiro, exceção à regra de portas para o MDM, segurar atualizações, interface da Samsung mantida; Headwind como gerenciador com o risco do Android 16 aceito, Cloudflare Tunnel para o MDM, emulador Android 16 no PC Windows.
- Testes no emulador Android 16 com RustDesk 1.5.5 (aceite de captura, appops, bloqueio, reinício, atualização).
- Próximas etapas em ordem (`planos/proximas-etapas.md`).
- Servidores em casa (19/12/2026): exemplos de `docker-compose` do RustDesk Server (só criptografado) e do Headwind MDM, com `env.example` sem segredos.
- Testes de 19/12/2026 no emulador: técnico entra sem toque dela (senha permanente), inclusive pelo servidor próprio; atualizar o RustDesk derruba a captura até reiniciar; Headwind como Device Owner no Android 16; teste de horas parcial (70 min); QR não testado.
- Teste O (19/12/2026): o Headwind religa a captura do RustDesk depois de uma atualização, sem reiniciar e sem toque, com uma mensagem `runCommand`.
- Teste de horas completo (19/12/2026): 4 h com a rede alternando, serviço de pé em todas as 49 medições e o técnico entrou nas 4 conexões.
- Testes P e Q (20/12/2026): comando do Headwind pelo MQTT religa a captura em ~5 s; conexão e controle pelo relay do servidor próprio.

### Mudou
- Nome de exemplo do responsável trocado para "Bruno" (atalho "Ajuda do Bruno").
- Este repositório passa a ser a única documentação mantida.

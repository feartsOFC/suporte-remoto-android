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

### Mudou
- Nome de exemplo do responsável trocado para "Bruno" (atalho "Ajuda do Bruno").
- Este repositório passa a ser a única documentação mantida.

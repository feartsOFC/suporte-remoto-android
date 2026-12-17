# suporte-remoto-android

Planos para dar suporte à distância ao celular Android de uma pessoa idosa da família (a avó) a partir de um homelab:
**Headwind MDM Community** para instalar apps e travar configurações, e **RustDesk** com servidor próprio para ver
a tela quando ela aceitar o pedido. Tudo gratuito e self-hosted.

![Arquitetura: você → homelab (Headwind MDM, servidor RustDesk) → celular dela](docs/img/arquitetura.jpeg)

**Situação:** planejamento. Nada instalado ainda; o fluxo vai ser ensaiado num Galaxy A51 antes do aparelho dela
(Galaxy A27 5G).

## Estrutura

| Pasta / arquivo | O que tem |
|---|---|
| [`planos/plano-de-acao.md`](planos/plano-de-acao.md) | Plano por fases (0 a 4): preparação do homelab, prova de conceito no A51, escolha do Samsung, entrega e operação; riscos e decisões |
| [`planos/conectividade.md`](planos/conectividade.md) | Como o celular, fora de casa, alcança o homelab: Tailscale × portas abertas × Cloudflare Tunnel; portas do RustDesk e do Headwind; acesso sem aprovação; testes em Android 16; verificação de CGNAT |
| [`planos/decisoes.md`](planos/decisoes.md) | Decisões tomadas, verificações e o que segue pendente |
| [`planos/proximas-etapas.md`](planos/proximas-etapas.md) | Próximas etapas em ordem: conexão remota no emulador, servidores em casa, PoC no A51, v0.1.0, A27 |
| [`docs/pesquisas/`](docs/pesquisas/) | Pesquisas com fontes (17/12/2026: como deixar o suporte confiável no Android 16) |
| [`testes/`](testes/) | Critérios e resultados dos testes de cada fase (a preencher na Fase 1) |
| [`servidores/`](servidores/) | Exemplos de instalação do Headwind MDM e do servidor RustDesk (a preencher na Fase 0) |
| `docs/img/` | Imagens usadas nos documentos |

## Decisões

Tudo hospedado em casa primeiro; serviços pagos só se ela tiver dificuldade. Ver [decisoes.md](planos/decisoes.md)
para a lista completa e o que segue pendente. Ponto principal da pesquisa: no Android 14+ nenhuma opção gratuita
mostra a tela sem um toque dela, então o caminho gratuito é suporte com um toque por sessão.

## Versões

O repositório começa a ser versionado (SemVer, [CHANGELOG](CHANGELOG.md), tags e releases) quando a estrutura estiver
completa: a primeira versão será a **v0.1.0**. Depois dela:

- **0.x** = planejamento e prova de conceito; **1.0.0** = celular entregue e funcionando, com os resultados dos testes aqui.
- **MINOR**: plano, fase, teste, decisão ou exemplo de servidor novo; resultado de teste registrado.
- **PATCH**: correção, texto, link.

Nomes de pessoas e endereços da rede de casa ficam fora do repositório.

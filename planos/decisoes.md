# Decisões

Registro das decisões do projeto, mais recentes em cima. Base: a
[pesquisa de 17/12/2026](../docs/pesquisas/2026-12-17-suporte-remoto-confiavel.md).

## 17/12/2026 — pendentes resolvidos

| # | Tema | Decisão | Consequência no plano |
|---|---|---|---|
| 4 | Quem gerencia o aparelho | **Headwind MDM Community**, com o risco do bug da tela de bloqueio em Samsung com Android 16 aceito. | Mitigações: cadastrar o A27 já no Android 16 (os relatos afetam aparelhos cadastrados antes de atualizar), segurar atualizações principais (decisão 8), acompanhar as issues #53/#69 do agente, usar só o APK oficial. Pior caso: reset de fábrica presencial. |
| 5 | Exceção à regra de portas | **Cloudflare Tunnel** só para o console/API HTTPS do Headwind. Nenhuma porta aberta no roteador. | Resolve o cadastro por QR (o celular resetado baixa o agente por HTTPS público, sem Tailscale) e dá ao MDM um caminho que não depende do Tailscale. A porta 31000 (MQTT) não passa pelo túnel: o agente usa long-polling, com comandos chegando com atraso. RustDesk continua pelo Tailscale. |
| — | Fonte da documentação | **Só este repositório é mantido.** Os documentos de origem (plano e conectividade) ficam congelados em 17/12/2026, com um aviso apontando para cá. | Mudanças de plano, testes e decisões entram aqui, com commit. |
| 7 | Emulador Android 16 | No PC Windows do responsável (Android Studio). | Testes do aceite de captura, do comando ADB `PROJECT_MEDIA` e do cadastro do Headwind em Android 16 AOSP; sem One UI, Knox ou Modo fácil. |

## 17/12/2026 — respostas às perguntas da pesquisa

| # | Tema | Decisão | Consequência no plano |
|---|---|---|---|
| 1 | Bloqueio de tela | PIN + desbloqueio por digital. | Depois de um reinício ninguém passa do PIN de longe: ela precisa desbloquear (digital não vale no 1º desbloqueio após reiniciar). Acesso sem ninguém no aparelho fica limitado ao celular já desbloqueado. |
| 2 | Configuração inicial | O celular passa pelas mãos do responsável antes da entrega. | Reset de fábrica, cadastro do MDM por QR, contas e permissões feitos em mãos. |
| 3 | Onde hospedar | Tudo no homelab. Serviços pagos só se ela tiver dificuldade com o caminho gratuito. | Caminho A da pesquisa: Headwind MDM Community + RustDesk, com um toque dela por sessão de tela. Knox Remote Support e Headwind Cloud ficam como plano de reserva. |
| 4 | Quem gerencia o aparelho (Device Owner) | Em aberto nesta data; resolvida acima. | — |
| 5 | Regra "nunca abrir portas" | Pode ter uma exceção para o canal do MDM. | O MDM ganha um caminho que não depende do Tailscale no celular. Forma (túnel, VPS ou porta) a decidir. |
| 6 | Licença Knox com CPF | Verificar. | Resultado em "Verificações". |
| 7 | Testes sem o A27 | Usar emulador Android 16. | Onde rodar o emulador a decidir. O emulador não tem One UI, Knox, Modo fácil nem Bloqueio automático. |
| 8 | Atualizações do sistema | Segurar até haver versão estável. | Política de atualização pelo MDM (adiar) e revisão manual antes de liberar cada versão principal. |
| 9 | Interface | Mexer o mínimo para ela não se perder. | Manter a tela inicial da Samsung e o Modo fácil; agente do Headwind em modo de fundo, sem launcher próprio e sem quiosque (testar no A51). |
| 10 | Contas | Contas Samsung e Google dela, com acesso do responsável. | Habilita Samsung Find e Google Find Hub como caminho de recuperação independente do homelab. |
| 11 | Orçamento | O mais baixo possível. | Gratuito primeiro; pago só pela decisão 3. |
| 12 | Prova de conceito | Testar tudo o que for possível no A51 (o A27 ainda não está disponível). | O A51 (Android 13) não reproduz o aceite do Android 14+ nem o bug do Headwind no Android 16: esses itens vão para o emulador e, depois, para o A27. |

## Verificações

- **Knox com CPF (17/12/2026):** não confirmado. A Samsung vende o Knox Suite pago por revendedores e pelo portal de
  empresas, e o descreve como "exclusivo para empresas"; nenhuma fonte mostra venda a pessoa física com CPF. O teste
  grátis é aberto por e-mail. Fontes: [Samsung Knox — revendedores](https://www.samsungknox.com/en/resellers),
  [Samsung Newsroom Brasil — Knox Suite para empresas](https://news.samsung.com/br/samsung-knox-suite-conheca-o-pacote-de-solucoes-de-seguranca-e-eficiencia-da-samsung-exclusivo-para-empresas),
  [Samsung EUA — Knox Suite Essentials, 1 ano](https://www.samsung.com/us/business/software/knox/knox-manage/knox-suite-essentials-plan-1-year-mi-kxkmswwc210).

## Pendentes

- Domínio para o Cloudflare Tunnel (o túnel com nome fixo exige um domínio na Cloudflare).

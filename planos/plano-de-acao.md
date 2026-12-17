# Plano de ação — MDM e suporte remoto do celular da avó

Atualizado em 17/12/2026. Complemento: [conectividade.md](conectividade.md).

> **Revisão em andamento.** A [pesquisa de 17/12/2026](../docs/pesquisas/2026-12-17-suporte-remoto-confiavel.md) e as
> [decisões](decisoes.md) mudam pontos deste plano (aceite obrigatório no Android 14+, bug do Headwind no Android 16,
> interface da Samsung mantida). As fases abaixo ainda não foram reescritas.

## Objetivo e premissas

O objetivo é dar suporte ao celular da avó à distância: instalar e atualizar apps, evitar que ela desconfigure o aparelho e ver a tela quando ela pedir ajuda. Tudo é validado primeiro no Galaxy A51, que funciona como laboratório.

**Confirmado**

- A avó mora longe e tem bastante dificuldade com o celular.
- O aparelho atual é um Xiaomi Redmi de entrada, comprado entre 2020 e 2022. O modelo exato é desconhecido.
- O A51 está disponível para a prova de conceito. Depois, ele vira o painel do homelab.
- Está em avaliação trocar o celular dela por um Samsung.

**Hipóteses a validar**

- O Modo fácil do Galaxy A27 5G convive com o launcher gerenciado do MDM (o recurso no aparelho está confirmado; a convivência, não).
- O homelab comporta dois serviços novos: o servidor do MDM e o servidor de acesso remoto.
- Suporte assistido, com ela aceitando o pedido de conexão, é suficiente para o dia a dia.

## Arquitetura proposta

Dois servidores gratuitos no homelab resolvem a maior parte: o Headwind MDM Community cuida dos apps e das configurações, e o RustDesk dá acesso à tela com o aceite dela.

![Você gerencia o celular da avó pelo homelab](../docs/img/arquitetura.jpeg)

Você opera tudo pelo console web e pelo cliente RustDesk; o celular só precisa alcançar o homelab pela internet.

| Camada | Ferramenta | O que resolve | Custo |
| --- | --- | --- | --- |
| Gerenciamento (MDM) | [Headwind MDM Community](https://h-mdm.com/headwind-mdm-version-comparison), self-hosted | Cadastro por QR, instalação silenciosa de apps, launcher gerenciado | Grátis, sem limite de aparelhos no próprio servidor |
| Tela remota | [RustDesk](https://rustdesk.com/docs/en/manual/mobile/) + servidor próprio | Ver e controlar a tela com ela aceitando o pedido | Grátis |
| Interface | [Modo fácil da Samsung](https://www.samsung.com/ae/support/mobile-devices/using-easy-mode-on-my-samsung-phone) | Ícones e textos maiores, tela inicial simplificada | Nativo, depende do modelo |
| Rede | Tailscale ou proxy reverso com HTTPS | Celular fora de casa alcançar os servidores | Grátis |

## Fase 0 — Preparação do homelab

Esta fase sobe os dois servidores e define como o celular, que fica fora da sua rede, vai alcançá-los.

- [ ] Criar um container para o servidor do Headwind MDM Community (console web e banco de dados). Seguir o instalador oficial e verificar se existe imagem Docker mantida.
- [ ] Criar um container para o servidor RustDesk (ID e relay). No app Android, o servidor próprio pode ser configurado lendo um QR code com host e chave.
- [ ] Decidir a exposição dos serviços (ver Pontos de decisão): Tailscale instalado no celular ou publicação via proxy reverso com HTTPS.
- [ ] Incluir os dois serviços no monitoramento já usado no homelab, como o Uptime Kuma.
- [ ] Configurar backup do banco de dados do MDM.

## Fase 1 — Prova de conceito no A51

A prova de conceito repete no A51 o fluxo completo que será feito no celular novo. Para virar Device Owner, o aparelho precisa estar zerado, então faça backup do A51 antes.

1. Fazer o reset de fábrica do A51.
2. Na tela de boas-vindas, cadastrar o aparelho no Headwind lendo o QR code gerado no console.
3. Configurar o launcher gerenciado e a lista de apps permitidos.
4. Instalar e atualizar um app de teste pelo console, sem tocar no aparelho.
5. Instalar o RustDesk apontando para o servidor próprio e abrir uma sessão a partir de outra rede, como o 4G.
6. Reiniciar o aparelho e anotar o que volta sozinho e o que exige um toque.
7. Ativar o Modo fácil e verificar se ele convive com o launcher do Headwind.

**Critérios de aprovação**

| Critério | Como medir | Resultado |
| --- | --- | --- |
| Cadastro por QR funciona | Aparelho aparece online no console | Não testado |
| App instalado à distância | App de teste aparece sem interação no aparelho | Não testado |
| Configurações protegidas | Itens bloqueados não ficam acessíveis no aparelho | Não testado |
| Tela remota fora de casa | Sessão RustDesk pelo 4G com um único toque de aceite | Não testado |
| Sobrevive a reinício | MDM e RustDesk voltam após reiniciar | Não testado |
| Interface simples | Modo fácil ou launcher gerenciado legível para ela | Não testado |

## Fase 2 — Escolha e preparação do novo Samsung

Trocar por um Samsung novo simplifica a implantação: o aparelho chega zerado e pode ser cadastrado no MDM na primeira inicialização, sem reset à distância.

O modelo recomendado é o **Galaxy A27 5G**: é o mais novo, tem mais desempenho e cerca de um ano a mais de suporte. O **Galaxy A17** fica como alternativa mais barata.

| Modelo | Chegada ao Brasil | Sistema de fábrica | Suporte prometido | Destaque |
| --- | --- | --- | --- | --- |
| [Galaxy A17](https://news.samsung.com/br/feitos-para-durar-samsung-apresenta-galaxy-a17-e-galaxy-a07-no-brasil) (alternativa) | set/2025 | Android 15, One UI 7 | 6 versões do Android e 6 anos de segurança; as fontes divergem entre 2031 e 2032 como fim | Mais barato; Knox Vault |
| [Galaxy A27 5G](https://www.oficinadanet.com.br/samsung/71085-samsung-lanca-galaxy-a27-brasil) (recomendado) | jul/2026 | Android 16, One UI 8.5 | 6 versões do Android e 6 anos de segurança; fim estimado em \~2032 | Snapdragon 6 Gen 3, tela de 120 Hz; lançado a R$ 2.299, visto por \~R$ 1.266 em dez/2026 ([TudoCelular](https://www.tudocelular.com/mercado/noticias/n258605/galaxya27-lancado-brasil-novo-design-oneui85.html)) |

**Modo fácil no A27 5G: confirmado.** O [manual do A27 5G (SM-A276B)](https://manuals.plus/samsung/sm-a276b-ds-galaxy-a27-5g-smart-phone-manual) lista o Modo fácil nas configurações de Tela, com ícones maiores e uma tela inicial simplificada. A [Samsung](https://www.samsung.com/ae/support/mobile-devices/using-easy-mode-on-my-samsung-phone/) também cita a linha Galaxy A entre os aparelhos compatíveis.

- Caminho: Configurações > Tela > Modo fácil.
- O que muda: ícones e textos maiores, tela inicial simplificada, teclado de alto contraste e um tempo maior de toque e segure, que evita toques acidentais ([Samsung EUA](https://www.samsung.com/us/support/answer/ANS10001572/); [SamMobile](https://www.sammobile.com/news/one-ui-tip-turn-on-easy-mode-samsung-galaxy-phone/)).
- Cuidado: o recurso já foi retirado de modelos de entrada, como o A13 após uma atualização ([Comunidade Samsung](https://us.community.samsung.com/t5/Discussions/Restore-quot-Easy-Mode-quot-to-One-UiI-for-ALL-models-of-Android/td-p/2381889)). Confirmar na loja que ele aparece no aparelho comprado.

* [ ] Comprar o Galaxy A27 5G depois de aprovar a Fase 1.
* [ ] Confirmar no site de suporte da Samsung que o modelo tem Modo fácil (Configurações > Tela > Modo fácil).
* [ ] Priorizar um modelo recente da linha Galaxy A, com mais anos de atualização restantes.
* [ ] Fazer o backup do WhatsApp e dos contatos do Redmi atual antes da troca.
* [ ] Garantir que a conta Google dela continue recuperável por ela ou pela família.
* [ ] Ligar o celular novo pela primeira vez já com o QR do Headwind pronto, repetindo os passos da Fase 1.

## Fase 3 — Implantação e entrega

O celular chega até ela já cadastrado, configurado e testado de longe; ela só precisa aprender um gesto: aceitar o pedido de ajuda.

- [ ] Configurar o aparelho com você presente, seja na sua casa antes de enviar ou em uma visita.
- [ ] Deixar na tela inicial um atalho grande para o RustDesk com um nome que ela reconheça, como “Ajuda do Bruno”.
- [ ] Ensinar a ela um único passo: abrir o atalho e tocar em aceitar quando você pedir por telefone.
- [ ] Fazer um teste completo de longe (instalar um app e abrir uma sessão de tela) antes de dar a entrega por concluída.
- [ ] Combinar o plano B: se a sessão remota falhar, ela liga e você orienta por voz.

## Fase 4 — Operação e suporte contínuo

Depois da entrega, a manutenção é feita pelo console do MDM e pelos alertas do monitoramento, sem depender dela relatar problemas.

- [ ] Uma vez por mês, conferir no console se o aparelho está online e com os apps atualizados.
- [ ] Manter os servidores do Headwind e do RustDesk atualizados e testar o backup do banco.
- [ ] Registrar cada atendimento (data, problema, solução) para descobrir o que vale bloquear ou automatizar.
- [ ] Ao final da Fase 1, resetar o A51 e transformá-lo no painel do homelab.

## Riscos, limitações e pontos de decisão

O maior limite é o Android: ver a tela à distância exige que ela aceite o pedido, então o plano assume suporte assistido, e não acesso sem ninguém do outro lado.

| Risco | Origem | Mitigação |
| --- | --- | --- |
| Toda sessão de tela precisa de consentimento | O Android exige aceitar a captura de tela a cada início do serviço; o RustDesk recomenda tratar o celular como suporte assistido ([RustDesk](https://rustdesk.com/blog/rustdesk-remote-control-android-ios)) | Atalho grande + treino de um único gesto (Fase 3) |
| Serviço de tela encerrado após horas | Relato de usuários de que o sistema derruba a gravação de tela depois de 2 a 3 horas ([issue #6192](https://github.com/rustdesk/rustdesk/issues/6192)) | Tirar o RustDesk da otimização de bateria; testar na Fase 1 |
| Recursos avançados do MDM são pagos | Controle remoto sem interação, modo quiosque, localização e bloqueio/reset remotos estão nas edições Premium e Enterprise do Headwind; o plugin de acesso remoto tem custo extra ([Headwind](https://h-mdm.com/headwind-mdm-version-comparison)) | Começar no Community; só avaliar pago se o assistido não bastar |
| Device Owner exige aparelho zerado | O cadastro por QR acontece na configuração inicial | Cadastrar o Samsung novo antes da entrega (Fase 2) |
| Servidor do homelab fora do ar | Sem servidor não há gerenciamento | Monitoramento e backup (Fase 0) |
| Exposição do homelab à internet | O celular dela acessa os servidores de fora da rede | Tailscale ou proxy com HTTPS (decisão abaixo) |

**Pontos de decisão**

- [ ] Exposição: Tailscale no celular dela (mais seguro, mas é mais um app que pode parar) ou servidores publicados via proxy reverso com HTTPS.
- [ ] Interface: launcher gerenciado do Headwind ou Modo fácil da Samsung. Os dois substituem a tela inicial; a Fase 1 mostra se convivem.
- [ ] Modelo do Samsung: Galaxy A27 5G recomendado; Galaxy A17 como alternativa mais barata. Modo fácil confirmado no manual do A27 5G.
- [ ] Se o suporte assistido não bastar: comparar o custo das edições pagas do Headwind com ferramentas comerciais de acesso remoto (não pesquisado ainda).

## Fontes

- [Headwind MDM — comparação de edições](https://h-mdm.com/headwind-mdm-version-comparison)
- [Headwind MDM — recursos do pacote Enterprise](https://h-mdm.com/?p=500)
- [Headwind MDM — Open-Source MDM](https://h-mdm.com/?p=494)
- [RustDesk — controle remoto de Android e iOS](https://rustdesk.com/blog/rustdesk-remote-control-android-ios)
- [RustDesk — manual do app Android](https://rustdesk.com/docs/en/manual/mobile/)
- [RustDesk — issue #6192, serviço encerrado após horas](https://github.com/rustdesk/rustdesk/issues/6192)
- [Samsung — Modo fácil no Galaxy](https://www.samsung.com/ae/support/mobile-devices/using-easy-mode-on-my-samsung-phone)
- [AirDroid — Modo fácil não está em todos os modelos](https://www.airdroid.com/remote-control/samsung-easy-mode/)

* [Samsung Newsroom — Galaxy A17 e A07 no Brasil](https://news.samsung.com/br/feitos-para-durar-samsung-apresenta-galaxy-a17-e-galaxy-a07-no-brasil)
* [TecMundo — lista de atualizações da Samsung](https://www.tecmundo.com.br/produto/412488-meu-celular-samsung-sera-atualizado-para-one-ui-9-confira-a-lista.htm)
* [4gnews — Galaxy com atualizações até 2033](https://4gnews.pt/samsung-garante-atualizacoes-para-estes-galaxy-ate-2033-ve-se-o-teu-esta-na-lista/)
* [Oficina da Net — Galaxy A27 5G no Brasil](https://www.oficinadanet.com.br/samsung/71085-samsung-lanca-galaxy-a27-brasil)
* [TudoCelular — Galaxy A27 no Brasil](https://www.tudocelular.com/mercado/noticias/n258605/galaxya27-lancado-brasil-novo-design-oneui85.html)

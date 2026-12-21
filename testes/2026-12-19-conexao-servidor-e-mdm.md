# Conexão remota, servidor próprio e MDM no emulador — 19/12/2026

Etapa 1 e parte da etapa 2 das [próximas etapas](../planos/proximas-etapas.md).

Ambiente: três emuladores do Android Studio no PC Windows, todos Android 16 (API 36), sem One UI:

- **celular dela**: o mesmo emulador de 17/12 (`google_apis`), RustDesk 1.5.5, PIN de teste;
- **celular do técnico**: emulador `google_apis_playstore` com o RustDesk 1.5.5 como cliente (não havia sessão aberta
  no Windows para usar o cliente de PC);
- **aparelho novo**: emulador `google_apis_playstore` criado do zero, sem conta, só para o cadastro no MDM.

Servidores: RustDesk Server 1.1.16 (`hbbs` + `hbbr`, `ENCRYPTED_ONLY=1`) e Headwind MDM Community 5.41.1 (agente 6.40),
num container em casa ([servidores](../servidores/README.md)).

## Resultados

| Teste | O que foi feito | Resultado |
|---|---|---|
| H · conexão | No celular dela: "aceitar sessões só por senha" + "usar só a senha permanente". O técnico digita ID e senha uma vez e marca "lembrar senha" | **Entrou sem ninguém tocar** no celular dela. O aviso "aceitar?" aparece por um instante, só com o botão de fechar, e some sozinho |
| I · controle | Home remoto pelo técnico | Funcionou |
| J · atualizar | Reinstalar o RustDesk com a sessão aberta; depois abrir o app; depois um sinal de boot falso (`QUICKBOOT_POWERON`) | A sessão cai e a **captura não volta** com nenhum dos dois. O controle (acessibilidade) continua ligado |
| K · reiniciar | Sinal de boot do sistema (`BOOT_COMPLETED`, só com root no emulador), sem PIN | A captura voltou e o técnico reconectou com a senha lembrada |
| L · horas | Medição a cada 5 min; Wi-Fi e "só dados" alternando a cada 30 min; conexão do técnico a cada hora | 1ª rodada: 70 min válidos (o PC que roda os emuladores foi desligado no meio). **2ª rodada (18:12–22:07): 4 h completas, serviço de pé nas 49 medições**, metade delas só com dados móveis, e as 4 conexões do técnico (+60, +120, +180, +240 min) viram a tela dela, com a captura ligada havia 7 h no fim |
| M · servidor próprio | Os dois RustDesk apontados para o servidor de casa (ID server + chave pública; relay e API vazios) | O celular dela se registrou no servidor próprio com o **mesmo ID**, a captura **não caiu** na troca, e o técnico entrou sem nenhum toque do lado dela. Na mesma rede a ligação vai direta: o relay não foi exercitado (o sufixo `/r` não é aceito no app Android) |
| N · MDM | Aparelho novo, sem conta: agente do Headwind baixado do próprio servidor, `adb shell dpm set-device-owner com.hmdm.launcher/.AdminReceiver`, servidor e ID do aparelho digitados no agente | **Device Owner** confirmado pelo Android; aparelho verde no painel (Android 16, modo MDM), apps da configuração instalados sozinhos. Permissões em amarelo (falta conceder extras ao agente) |
| O · religar pelo MDM | No aparelho do teste N, RustDesk preparado igual ao dela (appops `PROJECT_MEDIA` e `SYSTEM_ALERT_WINDOW`, acessibilidade, fora da otimização de bateria, "Start on boot"). Atualizar o app (a captura cai). No painel do Headwind, mensagem push `runCommand` com `am broadcast --user 0 -a com.carriez.flutter_hbb.DEBUG_BOOT_COMPLETED -n com.carriez.flutter_hbb/.BootReceiver` | **A captura voltou sem reiniciar e sem ninguém tocar**, cerca de 1 min depois do envio, com o agente do Headwind na frente. Sem `--user 0` o Android recusa (o agente não pode falar "com o usuário atual"). Pelo ADB o mesmo sinal religa na hora |
| P · MQTT (20/12) | Servidor do Headwind com a autenticação do MQTT desligada (`mqtt.auth` = 0) e a configuração em `mqttAlarm`. Aparelho do teste O religado: o agente conectou ao MQTT no boot. Atualizar o RustDesk (captura cai) e mandar o mesmo `runCommand` do teste O | **A captura voltou em ~5 s** (pela consulta HTTP, no teste O, levou ~1 min). O servidor não registrou entrega pela consulta HTTP: o comando veio pelo MQTT |
| Q · relay (20/12) | No celular do técnico, "Always connect via relay" no menu do contato dela; conectar pelo servidor próprio | O servidor de relay registrou a ligação pareada; o técnico **viu e controlou** o celular dela (Home remoto fechou as Configurações) pelo relay. Feito dentro de casa: de fora, o celular precisa da VPN (Tailscale), porque nenhuma porta é aberta no roteador |

## O que isso muda no plano
- Atualizar o RustDesk derruba a captura. O **Headwind religa de longe, sem reiniciar** (teste O): atualizar pelo MDM e,
  logo depois, mandar o `runCommand` do teste O. Reiniciar continua como plano B (ela digita o PIN). Segurar
  atualizações continua valendo.
- O sinal `DEBUG_BOOT_COMPLETED` é um recurso de teste do RustDesk: pode sumir numa versão nova. Antes de atualizar,
  conferir que ele continua no `BootReceiver` (`dumpsys package com.carriez.flutter_hbb`).
- Trocar o servidor do RustDesk não exige mexer na captura: dá para preparar o aparelho com o servidor público e trocar
  depois, de longe.
- O Headwind aceita o Android 16 como Device Owner sem problema.

## Limites
- **Cadastro por QR não testado**: a imagem do emulador não tem o assistente de configuração do Google (é ele que lê o
  QR) e a câmera virtual mostra uma sala falsa, sem o QR no campo de visão. O QR fica para o A51.
- Conexão só dentro de casa: o relay funciona (teste Q), mas de fora de casa (Tailscale) ainda falta.
- Teste de horas feito em emulador, num PC ligado na tomada: não mostra a economia de bateria da Samsung.
- Entrega de comandos do Headwind pelo MQTT (teste P): exige `mqtt.auth` = 0 no servidor, porque o agente pronto não
  autentica no MQTT do nosso servidor. A porta 31000 fica só dentro de casa ou pela VPN.
- Depois de ligar, um aparelho com PIN só religa o RustDesk quando alguém desbloqueia (o Android só avisa o boot aos
  apps depois do primeiro desbloqueio). Visto de novo em 20/12.
- Não é Samsung (One UI, Knox, Modo fácil, economia de bateria).

## Próximos
- Conectar de fora de casa pelo Tailscale (no A51).
- A51: cadastro por QR (apaga o aparelho; confirmar antes).

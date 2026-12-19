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
| L · horas | Medição a cada 5 min; Wi-Fi e "só dados" alternando a cada 30 min; conexão do técnico a cada hora | **70 min válidos**: serviço de pé em todas as medições, inclusive 30 min só com dados móveis, e conexão de +60 min ok (captura ligada havia 58 min). O PC que roda os emuladores foi desligado por um comando de desligar remoto no meio do teste; o resto das medições não conta. **Repetir as 4 h** |
| M · servidor próprio | Os dois RustDesk apontados para o servidor de casa (ID server + chave pública; relay e API vazios) | O celular dela se registrou no servidor próprio com o **mesmo ID**, a captura **não caiu** na troca, e o técnico entrou sem nenhum toque do lado dela. Na mesma rede a ligação vai direta: o relay não foi exercitado (o sufixo `/r` não é aceito no app Android) |
| N · MDM | Aparelho novo, sem conta: agente do Headwind baixado do próprio servidor, `adb shell dpm set-device-owner com.hmdm.launcher/.AdminReceiver`, servidor e ID do aparelho digitados no agente | **Device Owner** confirmado pelo Android; aparelho verde no painel (Android 16, modo MDM), apps da configuração instalados sozinhos. Permissões em amarelo (falta conceder extras ao agente) |

## O que isso muda no plano
- Atualizar o RustDesk derruba a captura e só um reinício traz de volta (ela digita o PIN). Reforça a decisão de
  **segurar atualizações** e, quando atualizar, fazer pelo MDM seguido de reinício.
- Trocar o servidor do RustDesk não exige mexer na captura: dá para preparar o aparelho com o servidor público e trocar
  depois, de longe.
- O Headwind aceita o Android 16 como Device Owner sem problema.

## Limites
- **Cadastro por QR não testado**: a imagem do emulador não tem o assistente de configuração do Google (é ele que lê o
  QR) e a câmera virtual mostra uma sala falsa, sem o QR no campo de visão. O QR fica para o A51.
- Conexão só dentro de casa: pela internet (Tailscale) e pelo relay ainda falta.
- Teste de horas incompleto (70 min).
- Não é Samsung (One UI, Knox, Modo fácil, economia de bateria).

## Próximos
- Repetir o teste de 4 h com o PC sem desligar.
- Conectar de fora de casa pelo servidor próprio (relay).
- Ver se o Headwind consegue religar o RustDesk depois de atualizar sem reiniciar o aparelho.
- A51: cadastro por QR (apaga o aparelho; confirmar antes).

# Emulador Android 16 + RustDesk — 17/12/2026

Ambiente: emulador do Android Studio, imagem `android-36;google_apis;x86_64` (Android 16, API 36, AOSP, sem One UI),
RustDesk 1.5.5 (APK x86_64 do GitHub, instalado por ADB), PIN de teste na tela de bloqueio.

| Teste | O que foi feito | Resultado |
|---|---|---|
| A · sem ajuste | Abrir o RustDesk e tocar em Start service | Pede 2 avisos do próprio RustDesk (anti-golpe com 9 s; "Screen capture") + "Share your screen with RustDesk?" do Android |
| C · bloquear | Serviço rodando; tela bloqueada sem PIN e com PIN | Captura **continuou** nos dois casos (fontes diziam que o Android 15 QPR1+ encerraria) |
| B · appops | `adb shell appops set com.carriez.flutter_hbb PROJECT_MEDIA allow` e Start service | Android **não perguntou**; captura ativa direto |
| D · reiniciar | Reiniciar o emulador | `PROJECT_MEDIA` continua `allow`; RustDesk não sobe sozinho sem "Start on boot" |
| E · start on boot | Ligar "Start on boot" (pede rodar sempre em segundo plano), reiniciar, só digitar o PIN | Captura **volta sozinha** em até 30 s após o PIN; antes do PIN nada roda (armazenamento trancado) |
| F · controle | `settings put secure enabled_accessibility_services com.carriez.flutter_hbb/.InputService` e reiniciar | "Input control" continua ligado |
| G · atualizar app | `adb install -r` do mesmo APK | Permissões ficam; **captura para** até reabrir o serviço ou reiniciar |

Configuração feita uma vez (com o celular em mãos): permissões de notificação, janela sobre outros apps, pasta de logs,
"Don't show again" no aviso anti-golpe, appops `PROJECT_MEDIA`, Acessibilidade, "Start on boot" + sem otimização de bateria.

## Limites
- Não é Samsung: One UI 8.5, Knox, Modo fácil, Bloqueio automático e a economia de bateria podem mudar o resultado.
- Não houve conexão remota real (senha fixa, aceitar sessão sem clique).
- Teste de minutos: queda do serviço depois de horas e troca Wi-Fi/4G não testadas.

## Próximos
- Senha permanente + sessão sem clique, conectando do PC.
- Reabrir o serviço após atualização sem toque (MDM ou reinício remoto).
- Emulador horas ligado alternando rede.
- Repetir no A51 (Samsung, Android 13) e no A27.

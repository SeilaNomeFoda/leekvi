# Leek VI

**Português** abaixo · **[English below](#english)**

Um launcher + camada de compatibilidade para rodar, no Windows, a build **Xbox Series** de um jogo a partir da **sua própria cópia**. **Não acompanha nenhum arquivo do jogo.** Você precisa ter o seu.

- **Motor "Leek VI NVIDIA":** base [VIctory‑NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) (DLSS, menu F1) com ajustes para placas de **8 GB** e **16 GB de RAM**, e uma correção que mantém as proteções de memória quando o jogo reinicia sozinho (sem ela, numa placa de 8 GB o jogo fechava com o erro `0x8007000E`).
- Nada aqui tem ligação com a desenvolvedora ou a distribuidora do jogo.

---

## Português

### Requisitos
- Windows 10 ou 11, 64 bits.
- Placa **NVIDIA** (o DLSS da NVIDIA é baixado na primeira vez, do GitHub da própria NVIDIA).
- A build foi feita para 32 GB de RAM e 12 GB de placa. Em **16 GB / 8 GB** roda, mas pode travar em cenas pesadas — aí o limite é o hardware.
- A sua cópia do jogo (a pasta com `game_scarlett_master.exe`).
- caso nao tenha a build e nem o game_scarllett estao aqui abaixo
- Build: magnet:?xt=urn:btih:465d6a0eac381e68ca77115f44f19f0c968b9590&tr=udp://open.tracker.cl:1337/announce
- game_scarlett: https://gofile.io/d/5bCESoy1

### Instalar
1. Baixe o **LeekVI-Instalador.exe** na aba [Releases](../../releases).
2. (Opcional, recomendado) Confira o arquivo: veja [Conferir o download](#conferir-o-download).
3. Abra o instalador. O Windows pode mostrar "editor desconhecido" (o arquivo não é assinado): clique em **Mais informações → Executar assim mesmo**.
4. Ele instala o launcher e o motor para a sua conta (sem precisar de administrador) e cria o atalho **Leek VI**.

### Como usar
1. Abra o atalho **Leek VI**.
2. Na primeira vez, aponte para a **pasta da sua cópia do jogo** (a que tem `game_scarlett_master.exe`).
3. Escolha a versão **Leek VI NVIDIA** na lista (botão "trocar versão") e clique em **JOGAR**.
4. **Na primeira vez de cada versão**, o jogo fecha e reabre sozinho depois de uns 20 segundos. **Isso é normal** — é um aquecimento que acontece uma vez.

### Abas do launcher
- **INÍCIO:** jogar, trocar de versão, ver o estado e avisos de atualização.
- **DESEMPENHO:** limite de 30 FPS, energia, pré‑carregar modelos e os ajustes do Windows (ver abaixo).
- **CONTROLES:** teclado e mouse (ver abaixo).
- **SAVES:** cópias de segurança dos seus saves, importar/restaurar.
- **MODS:** espaço para mods.
- **CONFIGURAÇÕES:** pastas, versão em uso, modo simples/avançado.

### Mouse e teclado (ligar, desligar, sensibilidade)
O jogo foi feito para controle. O launcher transforma teclado e mouse num controle que o motor entende. Tudo fica na aba **CONTROLES**:

- **Jogar com teclado e mouse** — liga/desliga tudo. **Desmarque para jogar só de controle.** Um controle Xbox de verdade funciona junto de qualquer jeito.
- **Mouse controla a câmera** — **marque para ligar o mouse**, desmarque para desligar só o mouse (mantendo o teclado). Usa o movimento cru do mouse, sem a aceleração do Windows.
- **Modo interface ao abrir menu ou mapa** — ao apertar **Esc** (Menu) ou **M** (mapa), o cursor fica livre para clicar; ao voltar a andar, volta ao jogo. Atalho **F8** força sair desse modo.
- **Esconder o cursor durante o jogo** — tira a setinha do mouse da tela.
- **Inverter eixo vertical** — para quem joga com o olhar invertido.
- **Sensibilidade** — barra de 0,10× a 5,00×. Se o mouse estiver **lento**, aumente. O padrão é 2,00×.
- **Sensibilidade nos menus** e **Compensar zona morta** e **Suavização** — ajustes finos; mexa só se precisar.
- **Como o jogo recebe a entrada:** *Automático*, *Controle virtual* (recomendado — instale o controle virtual se o launcher pedir) ou *Teclado (compatível)*.

> Se o mouse "bugar" ou ficar lento, aumente a **Sensibilidade** e confirme que **"Mouse controla a câmera"** está marcado. O botão **Instalar o controle virtual** deixa o mouse mais preciso.

### Para rodar melhor (não muda o gráfico)
Na aba **DESEMPENHO → Windows**:
- **Não deixar a placa de vídeo "cair" numa travada** — liga (pede administrador) e **reinicie o PC**. Evita o jogo fechar numa travada longa (erro "device removed").
- **Modo de Jogo do Windows** — ligar.
- **Gravação em segundo plano do Xbox Game Bar** — desligar (ela gasta memória da placa).

### Conferir o download
Na página de [Releases](../../releases) há um arquivo **SHA256SUMS.txt**. No PowerShell:
```powershell
Get-FileHash .\LeekVI-Instalador.exe -Algorithm SHA256
```
O resultado tem que ser igual ao que está no `SHA256SUMS.txt`. Se for diferente, **não abra** — baixe de novo.

### Se o jogo fechar
Quase sempre é falta de memória: a build pede 12 GB de placa e 32 GB de RAM, e em 8 GB / 16 GB o limite é o hardware. Feche o navegador e outros programas antes de jogar, e aplique os ajustes de **DESEMPENHO → Windows**.

### Licença e código‑fonte
O motor é software livre sob a **GNU GPL v3**. O código‑fonte correspondente está na Release (`fonte-leekvi-nvidia.zip`) e acompanha a instalação. Construído sobre:
[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA), [edsuuu/VI-BR-PORT](https://github.com/edsuuu/VI-BR-PORT), [skornuta/victory-memory-stack](https://github.com/skornuta/victory-memory-stack), [Marvisak/VIctory](https://github.com/Marvisak/VIctory) e os forks da comunidade creditados no código.

---

## English

A launcher + compatibility layer to run the **Xbox Series** build of a game on Windows, from **your own copy**. **It ships no game files.** You must bring your own.

- **"Leek VI NVIDIA" engine:** based on [VIctory‑NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) (DLSS, F1 menu), tuned for **8 GB** cards and **16 GB RAM**, with a fix that keeps the memory protections when the game restarts itself (without it, an 8 GB card crashed with `0x8007000E`).
- Not affiliated with the game's developer or publisher.

### Requirements
- Windows 10 or 11, 64‑bit.
- An **NVIDIA** card (NVIDIA's DLSS files are downloaded once, from NVIDIA's own GitHub).
- The build targets 32 GB RAM and a 12 GB card. On **16 GB / 8 GB** it runs but may crash in heavy scenes — that's a hardware limit.
- Your own copy of the game (the folder with `game_scarlett_master.exe`).

### Install
1. Download **LeekVI-Instalador.exe** from [Releases](../../releases).
2. (Optional, recommended) Verify it — see [Verify the download](#verify-the-download).
3. Run it. Windows may say "unknown publisher" (the file is unsigned): click **More info → Run anyway**.
4. It installs the launcher and engine for your user (no admin) and makes a **Leek VI** shortcut.

### How to use
1. Open the **Leek VI** shortcut.
2. First time, point it at **your game folder** (the one with `game_scarlett_master.exe`).
3. Pick the **Leek VI NVIDIA** version from the list and click **PLAY**.
4. **The first run of each version** restarts itself after ~20 seconds. **This is normal** — a one‑time warm‑up.

### Launcher tabs
- **INÍCIO (Home):** play, switch version, status and update notices.
- **DESEMPENHO (Performance):** 30 FPS cap, power, model preload, Windows tweaks.
- **CONTROLES (Controls):** keyboard and mouse (below).
- **SAVES:** back up / import / restore your saves.
- **MODS:** space for mods.
- **CONFIGURAÇÕES (Settings):** folders, active version, simple/advanced mode.

### Mouse & keyboard (enable, disable, sensitivity)
The game is made for a controller. The launcher turns keyboard+mouse into a controller the engine understands. All on the **CONTROLES** tab:

- **Jogar com teclado e mouse** (*Play with keyboard & mouse*) — master on/off. **Uncheck to play with a controller only.** A real Xbox pad always works too.
- **Mouse controla a câmera** (*Mouse controls the camera*) — **check to enable the mouse**, uncheck to turn off only the mouse (keeping the keyboard). Uses raw mouse input, no Windows acceleration.
- **Modo interface** (*Interface mode on menu/map*) — pressing **Esc** (Menu) or **M** (map) frees the cursor to click; walking returns to the game. **F8** forces out of this mode.
- **Esconder o cursor** (*Hide the cursor in‑game*).
- **Inverter eixo vertical** (*Invert vertical axis*).
- **Sensibilidade** (*Sensitivity*) — 0.10× to 5.00×. If the mouse feels **slow**, raise it. Default 2.00×.
- Menu sensitivity, deadzone compensation and smoothing are fine‑tuning — touch only if needed.
- **Input mode:** *Automático*, *Controle virtual* (virtual controller — recommended; install it if the launcher asks) or *Teclado (compatível)* (keyboard‑compatible).

> If the mouse feels laggy or glitchy, raise **Sensitivity** and make sure **"Mouse controla a câmera"** is checked. **Install the virtual controller** for a more precise mouse.

### Run better (doesn't change graphics)
In **DESEMPENHO → Windows**: turn on **"Não deixar a placa de vídeo cair numa travada"** (admin, then reboot) to avoid "device removed" crashes; turn on **Game Mode**; turn off **Xbox Game Bar background recording**.

### Verify the download
A **SHA256SUMS.txt** is attached to each [Release](../../releases). In PowerShell:
```powershell
Get-FileHash .\LeekVI-Instalador.exe -Algorithm SHA256
```
It must match the value in `SHA256SUMS.txt`. If it differs, **don't run it** — download again.

### If the game crashes
Almost always it's memory: the build wants a 12 GB card and 32 GB RAM; on 8 GB / 16 GB the limit is your hardware. Close your browser and other apps before playing, and apply the **DESEMPENHO → Windows** tweaks.

### License & source
The engine is free software under the **GNU GPL v3**. The corresponding source is in the Release (`fonte-leekvi-nvidia.zip`) and ships with the install. Built upon
[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA), [edsuuu/VI-BR-PORT](https://github.com/edsuuu/VI-BR-PORT), [skornuta/victory-memory-stack](https://github.com/skornuta/victory-memory-stack), [Marvisak/VIctory](https://github.com/Marvisak/VIctory) and the community forks credited in the source.

# Leek VI

**Português** abaixo · **[English below](#english)**

Um launcher + motor para rodar, no Windows, a build **Xbox Series** de um jogo a partir da **sua própria cópia**. **Não acompanha nenhum arquivo do jogo.** Você precisa ter o seu.

- **Motor "Leek VI NVIDIA":** base [larp](https://github.com/gamingwithhomie/larp) (GPL‑3.0), com o menu **F1** do Leek VI (imagem, DLSS/FSR, geração de quadros até 6x), a preparação de shaders no menu do jogo e os mods **Leek Menu** e **Superman**.
- Nada aqui tem ligação com a desenvolvedora ou a distribuidora do jogo.

---

## Português

### Requisitos
- Windows 10 ou 11, 64 bits.
- Placa **NVIDIA** (para placas AMD há outras versões na lista do launcher, ainda pouco testadas).
- Testado numa **RTX 5060 8 GB com 16 GB de RAM**: roda, mas cenas pesadas pedem mais. Mais RAM e placa maior ajudam.
- A sua cópia do jogo (a pasta com `game_scarlett_master.exe`).

### Instalar
1. Baixe o **LeekVI-Instalador.exe** na aba [Releases](../../releases) (a versão mais recente).
2. (Opcional, recomendado) Confira o arquivo: veja [Conferir o download](#conferir-o-download).
3. Abra o instalador. O Windows pode mostrar "editor desconhecido" (o arquivo não é assinado): clique em **Mais informações → Executar assim mesmo**.
4. Ele instala o launcher, o motor e os mods para a sua conta e cria o atalho **Leek VI**.

O launcher avisa quando sai uma versão nova e se atualiza sozinho.

### Como usar
1. Abra o atalho **Leek VI**.
2. Na primeira vez, aponte para a **pasta da sua cópia do jogo** (a que tem `game_scarlett_master.exe`).
3. Clique em **JOGAR**. A versão **Leek VI NVIDIA** já vem escolhida.
4. **Placa NVIDIA:** na primeira vez o launcher pergunta se pode aumentar a memória de shaders da placa (de fábrica é só 512 MB, e quando ela enche o jogo fecha com "GPU removida"). Clique **Sim** e depois **Sim** na permissão do Windows. É uma vez só.
5. **Preparação de shaders:** no menu do jogo aparece a contagem de shaders sendo preparados. Na primeira vez demora; depois vem do cache. Com **12 mil prontos**, **A** (controle) ou **Enter** pula a espera, e o resto fica pronto enquanto você joga (o começo fica mais pesado).

### No jogo
- **F1:** menu do motor: imagem, DLSS/FSR, **geração de quadros** (2x a 6x; 5x e 6x com DLSS numa RTX 50), FPS. Muda na hora.
- **F8:** abre o **Leek Menu** (spawner de veículos por categoria, armas, jogador e mais).
- **Teclado e mouse** são os do próprio motor: o mouse fica preso na janela e controla a câmera. Controle Xbox também funciona.

### Abas do launcher
- **INÍCIO:** jogar, trocar de versão, estado e avisos de atualização.
- **DESEMPENHO:** o cartão **Menu F1 do jogo** (console, DLSS, geração de quadros, FPS) e os ajustes do Windows.
- **CONTROLES:** teclado, mouse e controle.
- **SAVES:** cópias de segurança dos seus saves, importar e restaurar.
- **MODS:** Leek Menu, Superman e outros mods.
- **CONFIGURAÇÕES:** pastas, versão em uso, modo simples/avançado.

### Conferir o download
Na página de [Releases](../../releases) há um arquivo **SHA256SUMS.txt**. No PowerShell:
```powershell
Get-FileHash .\LeekVI-Instalador.exe -Algorithm SHA256
```
O resultado tem que ser igual ao que está no `SHA256SUMS.txt`. Se for diferente, **não abra**: baixe de novo.

### Se o jogo fechar
- **"GPU removida"** (código `-2005270523`): aceite o aviso da memória de shaders da NVIDIA (passo 4 acima). Se ainda cair, use o **DESEMPENHO → Windows → Não deixar a placa de vídeo "cair" numa travada** e reinicie o PC.
- **Falta de memória:** feche o navegador, o Discord e outros programas antes de jogar.
- O launcher mostra o motivo quando o jogo fecha. Para pedir ajuda, mande o arquivo `%LOCALAPPDATA%\LeekVI\logs\ultima-sessao.log`.

### Licença e código‑fonte
O motor e os mods são software livre sob a **GNU GPL v3**. O código‑fonte correspondente de cada versão **vai dentro do instalador** (arquivos `fonte-*.zip` na pasta instalada). Construído sobre:
[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp), [Marvisak/VIctory](https://github.com/Marvisak/VIctory) e os forks da comunidade creditados no código.
Os mods usam ScriptHook VI / modpapi, NativeDB (CC BY 4.0), MinHook (BSD‑2), Dear ImGui, Zydis e Zycore (MIT).

---

## English

A launcher + engine to run, on Windows, the **Xbox Series** build of a game from **your own copy**. **No game files are included.** You need your own.

- **"Leek VI NVIDIA" engine:** based on [larp](https://github.com/gamingwithhomie/larp) (GPL‑3.0), with Leek VI's **F1** menu (picture, DLSS/FSR, frame generation up to 6x), shader preparation in the game's menu, and the **Leek Menu** and **Superman** mods.
- Nothing here is affiliated with the game's developer or publisher.

### Requirements
- Windows 10 or 11, 64‑bit.
- An **NVIDIA** card (the launcher's list has other versions for AMD cards, less tested).
- Tested on an **RTX 5060 8 GB with 16 GB RAM**: it runs, but heavy scenes want more. More RAM and a bigger card help.
- Your copy of the game (the folder with `game_scarlett_master.exe`).

### Install
1. Download **LeekVI-Instalador.exe** from [Releases](../../releases) (the latest one).
2. (Optional, recommended) Verify it: see [Verify the download](#verify-the-download).
3. Run it. Windows may say "unknown publisher" (the file is not signed): click **More info → Run anyway**.
4. It installs the launcher, the engine and the mods for your account and creates the **Leek VI** shortcut.

The launcher tells you when a new version is out and updates itself.

### How to use
1. Open the **Leek VI** shortcut.
2. The first time, point it to **your game folder** (the one with `game_scarlett_master.exe`).
3. Click **PLAY**. **Leek VI NVIDIA** is already selected.
4. **NVIDIA card:** the first time, the launcher asks to raise the card's shader memory (only 512 MB by default; when it fills up the game closes with "GPU removed"). Click **Yes**, then **Yes** on Windows' permission prompt. Only once.
5. **Shader preparation:** the game's menu shows the count of shaders being prepared. Slow the first time, then it comes from the cache. With **12,000 ready**, **A** (controller) or **Enter** skips the wait; the rest is made while you play (the start is heavier).

### In game
- **F1:** the engine's menu: picture, DLSS/FSR, **frame generation** (2x to 6x; 5x and 6x with DLSS on an RTX 50), FPS. Applies instantly.
- **F8:** opens the **Leek Menu** (vehicle spawner by category, weapons, player and more).
- **Keyboard and mouse** are the engine's own: the mouse stays inside the window and drives the camera. An Xbox controller works too.

### Verify the download
The [Releases](../../releases) page has a **SHA256SUMS.txt** file. In PowerShell:
```powershell
Get-FileHash .\LeekVI-Instalador.exe -Algorithm SHA256
```
The result must match the one in `SHA256SUMS.txt`. If it doesn't, **don't run it**: download it again.

### If the game closes
- **"GPU removed"** (code `-2005270523`): accept the NVIDIA shader memory prompt (step 4 above). If it still happens, turn on **PERFORMANCE → Windows → don't let the video card "drop" on a freeze** and restart the PC.
- **Out of memory:** close the browser, Discord and other programs before playing.
- The launcher shows why the game closed. To ask for help, send `%LOCALAPPDATA%\LeekVI\logs\ultima-sessao.log`.

### License and source code
The engine and mods are free software under the **GNU GPL v3**. Each version's corresponding source code **ships inside the installer** (`fonte-*.zip` files in the install folder). Built on:
[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp), [Marvisak/VIctory](https://github.com/Marvisak/VIctory) and the community forks credited in the code.
The mods use ScriptHook VI / modpapi, NativeDB (CC BY 4.0), MinHook (BSD‑2), Dear ImGui, Zydis and Zycore (MIT).
portwatch-verify-gxxf4ntvddqi

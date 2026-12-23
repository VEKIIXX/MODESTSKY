# MODESTSKY
**ModestSky** é uma skill de controle local do PC para agentes de IA: o agente vê a tela (print), clica, digita, arrasta, rola, segura teclas, abre/foca janelas, usa desktops virtuais e grava a tela ao vivo — tudo pelo chat, sem API key e sem instalar `.exe`.
<img width="809" height="346" alt="image" src="https://github.com/user-attachments/assets/c5bb583b-e6e6-4c14-98b8-f35452b8a76a" />

Tudo roda com **Windows PowerShell 5.1** e C# compilado em memória (`Add-Type`). O cursor do agente é o ponteiro normal do Windows desenhado num overlay próprio *click-through*; o ponteiro real do usuário não é movido. Nas gravações aparece uma pílula `REC` com botão quadrado de encerrar.

## Recursos

- **Tela:** `shot` (print em PNG) e `shot arquivo x y w h [zoom]` (recorte ampliado para alvos pequenos; informa `origem` e `zoom`).
- **Mouse:** `click`/`dblclick`/`drag` por mensagens Win32 (sem tocar no ponteiro real) e com variante `real` (clique físico, para jogos/apps que ignoram mensagens); `scroll`, `rel DX DY` (movimento relativo para jogos), `down`/`up`, `glide`/`cursor` (cursor do agente).
- **Teclado:** `type` (unicode, acentos), `key` (atalhos e combos), `keydown`/`keyup`/`hold` (segurar teclas), aliases como `primary+c`, `win+r`, `pgdn`, `spacebar`.
- **Janelas:** `windows`, `fg` (janela em primeiro plano), `focus TITULO|PID` (foco real), `open`, `run`, `wait`.
- **Lotes:** `do "click 100 200 ; wait 300 ; type ola ; key enter"` executa vários passos em sequência.
- **Desktops virtuais:** `desk current|new|left|right|which|move`.
- **Live:** `live start [arquivo.mp4]` grava com `ffmpeg` (gdigrab, 15 fps, H.264) e mostra a pílula REC clicável; `live stop` finaliza; `agent hide` oculta o cursor do agente.
- **Manual para o agente:** `SKILL.md` e `AGENTS.md` trazem o loop de trabalho (olhar o print → agir → olhar o print novo → conferir; nunca repetir ação que falhou; não afirmar sucesso sem evidência; limpar prints/gravações ao terminar).

## Conteúdo do repositório

```
modestsky/
  README.md
  LICENSE
  pc-control.superskill     pacote pronto da skill (ZIP com a pasta pc-control/ dentro)
  pc-control/
    SKILL.md                manual da skill para o agente
    AGENTS.md               regras de conduta/limpeza do agente
    scripts/
      pc.ps1                CLI (pc help lista tudo)
      pc.cs                 automação Win32 (mouse, teclado, print/recorte, janelas, desktops)
      agent.ps1             inicia overlay + gravador em segundo plano
      agent.cs              overlay do cursor do agente, pílula REC clicável, servidor TCP e ffmpeg
```

## Requisitos

- Windows 10/11, Windows PowerShell 5.1.
- `ffmpeg` no `PATH` apenas para gravação (`live`).
- Nenhuma API key, nenhum binário `.exe`.

## Instalação

1. Baixe `pc-control.superskill` (é um ZIP renomeado com a pasta `pc-control/` dentro) ou clone este repositório.
2. Coloque a pasta `pc-control/` na pasta de skills do seu agente — por exemplo `%USERPROFILE%\.claude\skills\pc-control` — ou extraia o `pc-control.superskill`.
3. Peça ao agente para usar a skill `pc-control` (ou rode os comandos você mesmo).

## Uso

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "<pasta>\pc-control\scripts\pc.ps1" <comando> [argumentos]
```

Exemplos:

```powershell
... pc.ps1 help
... pc.ps1 shot C:\Temp\tela.png
... pc.ps1 click 420 250
... pc.ps1 type "ola mundo"
... pc.ps1 do "click 420 250 ; wait 400 ; type ola ; key enter"
... pc.ps1 live start
... pc.ps1 live stop
... pc.ps1 agent hide
```

O `pc help` (ou `pc` sem argumentos) lista todos os comandos e o loop de uso.

## Loop de trabalho do agente

1. `pc shot` → leia a imagem e localize o alvo.
2. Aja (`click`, `type`, `key`, `scroll`, `drag`, `hold`, …) — coordenadas em pixels da tela, origem no canto superior esquerdo.
3. `pc shot` de novo e confira se a tela mudou antes de continuar.
4. Se não surtiu efeito, não repita igual: confira `pc fg`, foque com `pc focus`, tente `real`, ou mude de estratégia.
5. Ao terminar: `pc agent hide` (ou `pc live stop`) e apague os prints/gravações que o agente criou — veja `pc-control/AGENTS.md`.

Gravações sem caminho informado vão para `Videos\ModestSky\live_AAAAMMDD_HHMMSS.mp4`; prints sem caminho vão para `%TEMP%\pc\shot_*.png`.
# testes
abrir o notas,promptar,abrir apps e talvez editar videos,da pra economizar um tempão com o modestsky
## Licença

LGPL 3.0 — veja [`LICENSE`](LICENSE).

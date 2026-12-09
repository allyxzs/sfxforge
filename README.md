# 🔊 SfxForge — Sintetizador de efeitos sonoros para jogos

![HTML](https://img.shields.io/badge/HTML-5-orange) ![CSS](https://img.shields.io/badge/CSS-3-blue) ![JS](https://img.shields.io/badge/JS-puro-yellow) ![zero dependências](https://img.shields.io/badge/dependências-zero-brightgreen) ![pt-BR](https://img.shields.io/badge/idioma-pt--BR-green)

Crie efeitos sonoros para jogos direto no navegador — pulo, moeda, explosão, vitória e mais — tudo sintetizado na hora com WebAudio, sem nenhum arquivo de áudio. Ajuste o tom, a duração e o tipo de onda e exporte em WAV.

![Demonstração](assets/demo.gif)

## ✨ O que ele faz

- **10 efeitos 100% sintetizados** — Pulo, Moeda, Dano, Explosão, Power-up, Laser, Cura, Clique, Vitória e Game Over. Cada um é uma função de síntese (osciladores, ruído, envelopes, deslize de tom, filtros), sem samples.
- **Editar cada efeito** — tom (0,5×–2×), duração, volume, tipo de onda (senoidal, quadrada, dente de serra, triangular) e um parâmetro extra por efeito (deslize, brilho, impacto, tamanho, velocidade, andamento).
- **Osciloscópio ao vivo** — veja a onda do último efeito tocado enquanto ajusta os controles.
- **Tocar ao vivo** — clique no card ou use as teclas `Q W E R T Y U I O P`; `Espaço` toca os 10 em sequência.
- **6 presets retrô** — Moeda 8-bit, Pulo retrô, Laser espacial, Explosão clássica, Fanfarra de vitória e Derrota melancólica. Um clique aplica o som pronto.
- **Biblioteca** — salve efeitos personalizados com nome no navegador, com autosave de tudo o que você mexe.
- **Exportar** — WAV de cada efeito (44,1 kHz, estéreo, renderizado com `OfflineAudioContext`), todos os 10 WAVs de uma vez, e JSON com a definição do efeito para importar de volta.
- **Lia de mascote** — o sprite 16×16 dela no cabeçalho.

## 🚀 Como usar

1. Abra o site (ou o `index.html` direto no navegador — não precisa de servidor)
2. Clique num efeito para ouvir — ou aperte a tecla dele
3. Ajuste os controles do editor e ouça a mudança na hora
4. Salve com um nome na biblioteca ou exporte em WAV/JSON

![Editor com a Moeda tocando](assets/print-editor.png)
![Biblioteca com efeito salvo](assets/print-export.png)

## ⌨️ Atalhos

| Tecla | Ação |
|---|---|
| `Q W E R T Y U I O P` | Tocar os 10 efeitos |
| `Espaço` | Tocar os 10 em sequência |
| Clique no card | Selecionar o efeito para editar |

## 🛠️ Como funciona

- **Arquivo único** (`index.html`), HTML + CSS + JS puro, **zero dependências**
- Cada efeito é uma função que agenda osciladores e ruído filtrado no `AudioContext`, com envelopes de ganho e rampas de frequência — o mesmo padrão de síntese do BeatForge
- O export WAV renderiza o efeito num `OfflineAudioContext` (44,1 kHz, estéreo) e escreve o RIFF na mão, sem biblioteca
- O JSON exportado tem o formato próprio do SfxForge: `{app, version, effect, name, params}`
- Efeitos salvos e autosave vivem em `localStorage` (`sfxforge_saved_v1` e `sfxforge_current_v1`)
- Nada é enviado para servidor nenhum — tudo acontece no seu navegador

## ✅ Verificação

Testado com Playwright + headless Chromium, **22/22 verificações, zero erros de JS**:

- os 10 efeitos tocam pelo botão e pelas teclas Q–P;
- sliders alteram os parâmetros e tocar depois não quebra; aleatório muda, reset volta ao padrão; preset Moeda 8-bit aplica onda quadrada e tom 1,2×;
- **WAV exportado é um RIFF válido** — Moeda 59,1% da janela sonora com som (pico 0,619, 157.924 bytes), Explosão 51,4% (pico 1,262, 220.544 bytes), Pulo 51,5% (pico 0,554, 132.344 bytes); download real do WAV confirmado;
- JSON exportado/importado em round-trip, JSON inválido rejeitado;
- salvar na biblioteca + reload mantém o efeito e o autosave; tocar todos em sequência; volume master; mascote Lia desenhado (166 pixels opacos).

Prints e GIF acima são capturas reais do app rodando.

## ⚠️ Limites honestos

- Os sons são **sintetizados**, não samples reais — o timbre é de sintetizador, não de gravação de estúdio.
- O WAV exporta **um efeito por vez** (ou os 10, um arquivo cada) — não é uma trilha mixada.
- O pico do render bruto da Explosão passa de 1,0 (1,262) e é limitado a 1,0 na escrita do WAV — o som é real, mas os picos mais altos são aparados no arquivo.
- Efeitos salvos e autosave vivem **só nesse navegador** (localStorage) — trocar de navegador ou limpar os dados apaga tudo. Use o JSON para guardar.
- O navegador exige um clique antes de liberar o áudio (política de autoplay): o primeiro som só sai depois de interagir com a página.
- No celular, o áudio pode pausar ao trocar de aba ou bloquear a tela.

## 💜 Feito com

SfxForge é parte da família Forge — feito para o fluxo de pixel art e música do Lia Adventure, junto com o [BeatForge](https://allyxzs.github.io/beatforge/) (beat maker), o [PixelForge](https://allyxzs.github.io/pixelforge/) (editor de pixel art), o [PaletteForge](https://allyxzs.github.io/paletteforge/) (extrator de paletas), o [TileForge](https://allyxzs.github.io/tileforge/) (mapas em tiles) e o [PianoMagic](https://allyxzs.github.io/pianomagic/).

Feito com ♥ e WebAudio — seus sons nunca saem do seu navegador.

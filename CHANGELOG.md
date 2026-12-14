# Changelog — SfxForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico. Sem datas inventadas: o README não registra a
data de lançamento da versão atual.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible` em botões, links e campos), para deixar claro
  qual controle está focado.

## [1.0.0]

Versão atual publicada (número `1.0.0` no formato JSON exportado pelo app).
Recursos conforme descrito no `README.md`:

- Sintetizador de efeitos sonoros para jogos em arquivo único (`index.html`),
  HTML + CSS + JS puro, zero dependências e pt-BR, com a Lia de mascote.
- 10 efeitos 100% sintetizados com WebAudio, sem samples: Pulo, Moeda, Dano,
  Explosão, Power-up, Laser, Cura, Clique, Vitória e Game Over.
- Edição de cada efeito: tom (0,5×–2×), duração, volume, tipo de onda e um
  parâmetro extra por efeito.
- Osciloscópio ao vivo e reprodução pelo clique no card ou pelas teclas
  `Q W E R T Y U I O P`; `Espaço` toca os 10 em sequência.
- 6 presets retrô aplicáveis com um clique.
- Biblioteca de efeitos personalizados salvos no navegador, com autosave
  (`localStorage`).
- Exportação em WAV (44,1 kHz, estéreo, via `OfflineAudioContext`) de cada
  efeito ou dos 10 de uma vez, e em JSON no formato próprio do SfxForge para
  importar de volta.

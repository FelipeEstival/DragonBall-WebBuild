# Jogo Dragon Ball — WebGL

Este repositório contém a **build compilada para web (Unity WebGL)** de um **projeto acadêmico** desenvolvido na faculdade.

## Jogar Online

Acesse o jogo diretamente pelo navegador via GitHub Pages:

**[Jogar agora — https://felipeestival.github.io/DragonBall-WebBuild/](https://felipeestival.github.io/DragonBall-WebBuild/)**

> **Observação:** Por se tratar de uma build Unity WebGL, o carregamento inicial pode levar alguns segundos dependendo da conexão. Recomenda-se utilizar navegadores modernos (Chrome, Edge ou Firefox) em desktop com suporte a WebGL 2.

## Como rodar localmente

Por restrições de segurança dos navegadores, builds Unity WebGL não funcionam abrindo o `index.html` diretamente (`file://`). Para testar localmente, inicie um servidor HTTP simples na raiz do projeto:

```bash
python3 -m http.server 8000
```

Depois, abra [http://localhost:8000](http://localhost:8000) no navegador.

## Estrutura do repositório

- `index.html` — página principal que carrega o player Unity WebGL.
- `Build/` — arquivos da build compilada (`.data`, `.wasm`, `.framework.js` e `.loader.js`) sem compressão prévia para compatibilidade com o GitHub Pages.
- `TemplateData/` — estilos e recursos visuais da tela de carregamento.

## Repositório do projeto Unity

O código-fonte e o projeto completo da Unity estão disponíveis em:

**[https://github.com/FelipeEstival/DragonBall-Unity-2d](https://github.com/FelipeEstival/DragonBall-Unity-2d)**

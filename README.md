# projects-bim

Visualização 3D de projetos BIM pela web, pensada para abrir por QR Code no celular.

**Conversor IFC → HTML:** https://lukanrian.github.io/projects-bim/

## Como publicar um projeto

1. Abra o conversor, arraste o arquivo `.ifc` e escolha as categorias que devem aparecer.
2. Preencha título, subtítulo e o **nome da pasta do projeto** (ex.: `0045-residencia-chacara-102`).
3. Baixe o **pacote .zip** e o **QR Code (.png)**.
4. Descompacte o .zip: ele traz uma pasta com `index.html` e `modelo.glb`.
5. Aqui no GitHub: **Add file → Upload files**, arraste a pasta inteira e clique em **Commit changes**.
6. Em 1 a 5 minutos o projeto fica disponível em `https://lukanrian.github.io/projects-bim/NOME-DA-PASTA/`.

Para atualizar um modelo, envie um novo `modelo.glb` com o mesmo nome dentro da mesma pasta: o link e o QR Code continuam valendo.

## Observações

- O upload pelo site do GitHub aceita arquivos de até 25 MB. Se o modelo passar disso, desmarque categorias no conversor.
- O repositório é público: qualquer pessoa com o link pode baixar o `modelo.glb`. Publique apenas o que pode ser compartilhado com o cliente.
- O conversor lê o IFC no próprio navegador; o arquivo não é enviado para nenhum servidor.

## Estrutura

```
index.html        conversor IFC → HTML
lib/              bibliotecas do conversor (three.js, web-ifc, JSZip, qrcode-generator)
NOME-DO-PROJETO/  uma pasta por projeto publicado (index.html + modelo.glb)
```

Bibliotecas de terceiros: [three.js](https://github.com/mrdoob/three.js) (MIT), [web-ifc](https://github.com/ThatOpen/engine_web-ifc) (MPL-2.0), [JSZip](https://github.com/Stuk/jszip) (MIT/GPLv3), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT). O visualizador dos projetos usa o [model-viewer](https://github.com/google/model-viewer) (Apache-2.0).

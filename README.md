# projects-bim

Visualização 3D de projetos BIM pela web, pensada para abrir por QR Code no celular.

**Conversor IFC → HTML:** https://lukanrian.github.io/projects-bim/

## Como publicar um projeto

1. Abra o conversor e arraste o arquivo `.ifc`. Escolha as categorias que devem aparecer e preencha título e subtítulo.
2. No passo **4. Salvar no GitHub**, cole a chave de acesso (token) e clique em **Conectar**. Com "Lembrar" marcado, isso é feito uma vez só por computador.
3. Escolha a **pasta do projeto** existente ou **+ Criar nova pasta** (o nome padrão é o código numérico do arquivo, ex.: `0045`).
4. Clique em **Enviar para o GitHub**. Dentro da pasta do projeto é criada uma subpasta com o nome do arquivo IFC, contendo a página, o modelo e o QR Code.
5. Em 1 a 5 minutos o projeto abre em `https://lukanrian.github.io/projects-bim/PASTA/NOME-DO-ARQUIVO/`. O QR Code em PNG fica na mesma subpasta.

Os arquivos saem com o mesmo nome do IFC, só com a extensão trocada (ex.: `0045-RE-HID.ifc` → `0045-RE-HID.glb` e `0045-RE-HID.png`). Ao enviar de novo o mesmo arquivo para a mesma pasta, o conversor pede confirmação e substitui; o link e o QR Code continuam valendo.

O modelo é comprimido com Draco antes do envio (opção no passo 3), o que costuma deixá-lo de 10 a 30 vezes menor e muito mais rápido de abrir no celular.

### Criar a chave de acesso (uma vez)

1. Abra <https://github.com/settings/personal-access-tokens/new> (Fine-grained token).
2. Nome: `conversor-ifc`; validade: a que preferir (ex.: 1 ano).
3. **Repository access → Only select repositories → projects-bim**.
4. **Permissions → Repository permissions → Contents: Read and write**. Nada mais.
5. **Generate token**, copie e cole no conversor.

A chave só dá acesso a este repositório e fica guardada apenas no navegador de quem a colou. Para apagá-la, clique em **Desconectar** no conversor; para revogá-la, apague o token nas configurações do GitHub.

### Sem chave

Baixe o **pacote .zip**, descompacte e, aqui no GitHub, use **Add file → Upload files** arrastando a pasta inteira (limite de 25 MB por arquivo pelo site).

## Observações

- Pelo envio direto do conversor, cada modelo pode ter até 95 MB; pelo upload manual no site do GitHub, até 25 MB. Se passar, desmarque categorias no conversor.
- Nomes de arquivo sem espaços nem acentos geram links mais limpos no QR Code (ex.: `0045-RE-HID-EX-000`).
- O repositório é público: qualquer pessoa com o link pode baixar o modelo `.glb`. Publique apenas o que pode ser compartilhado com o cliente.
- O conversor lê o IFC no próprio navegador; o arquivo não é enviado para nenhum servidor.

## Estrutura

```
index.html        conversor IFC → HTML
lib/              bibliotecas do conversor (three.js, web-ifc, JSZip, qrcode-generator)
PROJETO/          uma pasta por projeto (ex.: 0045)
  NOME-DO-IFC/    uma subpasta por arquivo: index.html, NOME-DO-IFC.glb, NOME-DO-IFC.png
```

Bibliotecas de terceiros: [three.js](https://github.com/mrdoob/three.js) (MIT), [glTF-Transform](https://github.com/donmccurdy/glTF-Transform) (MIT), [Draco](https://github.com/google/draco) (Apache-2.0), [web-ifc](https://github.com/ThatOpen/engine_web-ifc) (MPL-2.0), [JSZip](https://github.com/Stuk/jszip) (MIT/GPLv3), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT). O visualizador dos projetos usa o [model-viewer](https://github.com/google/model-viewer) (Apache-2.0).

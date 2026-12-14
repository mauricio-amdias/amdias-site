# Site AM Dias Imóveis

Site estático (HTML, CSS e JavaScript, sem build), publicado pelo Netlify a partir da branch `main`.

## Estrutura

- `index.html`: o site inteiro (início, página Sobre e landing page de cada imóvel)
- `dados.js`: dados dos imóveis (textos, preços, ficha técnica, características e lista de fotos)
- `fotos/ref-XX/`: fotos de cada imóvel, numeradas na ordem da galeria (`01-p.jpg` é a miniatura da capa)
- `assets/logo.png`: logo

## Como atualizar

- **Preço, texto ou ficha:** edite o imóvel em `dados.js`.
- **Fotos:** coloque os arquivos em `fotos/ref-XX/` e liste os nomes (sem `.jpg`) em `fotos` ou `plantas` no `dados.js`.
- **Imóvel novo:** copie um bloco existente em `dados.js`, troque a referência (`ref`) e crie a pasta `fotos/ref-XX/`.

Cada imóvel abre em `#imovel-XX`, por exemplo `https://seusite/#imovel-9`.

## Netlify

- Comando de build: (vazio)
- Diretório de publicação: raiz do repositório

## Redirecionamentos

O arquivo `_redirects` leva os endereços do site antigo (como `/imovel/...-ref-9/` e `/sobre/`) para as páginas equivalentes do site novo. Ao tirar um imóvel do site, troque o destino dele nesse arquivo para `/`.

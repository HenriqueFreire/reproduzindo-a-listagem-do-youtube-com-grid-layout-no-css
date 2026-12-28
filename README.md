# Reproduzindo a Listagem do YouTube com Grid Layout no CSS

Desafio de projeto da **Formação CSS Web Developer (DIO)** com o objetivo de reproduzir a página de listagem de vídeos do YouTube aplicando **CSS Grid Layout**.

## Tecnologias utilizadas

- **HTML5** semântico
- **CSS3** com foco em **CSS Grid Layout** (`grid-template-areas`, `repeat(auto-fill, minmax())`, `gap`, `place-items`, `aspect-ratio`) e responsividade

## O que foi implementado

- **Macroestrutura com `grid-template-areas`:** cabeçalho (`header`), barra lateral (`sidebar`) e área principal (`main`).
- **Header fixo (`position: sticky`):** botão de menu, logotipo em SVG, barra de pesquisa e ações do usuário.
- **Sidebar navegável:** links de navegação com ícones SVG inline e separadores.
- **Grade responsiva de 12 vídeos:** thumbnails em `aspect-ratio: 16 / 9`, badge de duração, avatar do canal, título, nome do canal e estatísticas.
- **Adaptação para telas menores:** sidebar compacta abaixo de `900px` e layout em coluna única abaixo de `600px`.

## Referência do desafio

- Protótipo no Figma: [Desafio Grid - DIO](https://www.figma.com/file/KknwioExyqKD3D2eSVFrcW/Desafio-Grid---DIO?node-id=0%3A1)

## Como visualizar

Abra o arquivo `index.html` diretamente no navegador.

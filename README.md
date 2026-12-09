# Portfólio — Miguel Guilherme Barbosa

Página de portfólio pessoal desenvolvida como projeto final da disciplina de **LIMA** no curso de Desenvolvimento de Sistemas (SESI / SENAI — 2026).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

## Sobre o projeto

O projeto reúne minha apresentação, projetos acadêmicos, habilidades e contato em uma única página feita com **HTML5 e CSS3 puros** (sem frameworks como Bootstrap ou Tailwind), com foco em praticar estrutura semântica, layout responsivo e estilização para impressão.

## Escolhas de código (`index.html` e `css/style.css`)

### No HTML (`index.html`)

- **Tags semânticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) no lugar de várias `<div>`:** deixam o código mais organizado e fácil de entender, além de ajudarem na acessibilidade e na leitura da estrutura pelos navegadores.
- **Navegação por âncoras (`href="#sobre"`, `#projetos`, etc.) no lugar de várias páginas `.html`:** como é um portfólio direto, usar seções na mesma página evita ter que duplicar cabeçalho e rodapé em vários arquivos.
- **Botão com `onclick="window.print()"` no lugar de bibliotecas externas de PDF:** usa o próprio recurso de impressão do navegador para gerar o currículo em PDF, mantendo o projeto leve e sem dependências.

### No CSS (`css/style.css`)

- **Variáveis no `:root` (`--cor-primaria`, `--cor-secundaria`, etc.) no lugar de repetir códigos hexadecimais:** centraliza a paleta de cores e a fonte em um só lugar, facilitando ajustes visuais sem precisar alterar linha por linha.
- **CSS Grid (`grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`) nos cards de projeto:** escolhido no lugar de larguras fixas ou Flexbox porque ajusta automaticamente a quantidade de colunas conforme o tamanho da tela.
- **Flexbox (`display: flex` + `flex-wrap: wrap`) no cabeçalho, botões, tags e habilidades:** usado nesses pontos no lugar do Grid por serem elementos em linha única que só precisam de alinhamento e quebra automática quando faltar espaço.
- **`position: sticky` no menu (`#topo`) no lugar de `position: fixed`:** mantém a barra fixa no topo durante a rolagem sem tirar o elemento do fluxo da página, evitando que o cabeçalho cubra o início do conteúdo.
- **`column-count: 2` na seção "Sobre Mim" no lugar de duas `<div>` separadas:** divide o texto em duas colunas no desktop de forma automática e volta para `1` coluna no celular via `@media (max-width: 768px)`.
- **`object-fit: cover` e `object-position: 0% 15%` na foto de perfil:** garante que a imagem preencha a moldura redonda (`border-radius: 50%`) sem distorcer e mantendo o foco no rosto.
- **`scroll-behavior: smooth` no `html`:** cria a rolagem suave ao clicar nos links do menu usando apenas CSS, sem precisar escrever JavaScript.
- **`@media print` e `@page` no lugar de criar um arquivo separado para currículo:** adapta a própria página na hora de imprimir/salvar em PDF (escondendo o menu e botões, trocando o fundo escuro por branco e mostrando o endereço dos links).

## Estrutura

```text
Lima_projetoFinal/
├── css/
│   └── style.css
├── images/
│   └── imagem.jpeg
└── index.html
```

## Como abrir

Clone o repositório e abra o `index.html` no navegador (ou use o Live Server no VS Code):

```bash
git clone https://github.com/Llllggcctrc/Lima_projetoFinal.git
cd Lima_projetoFinal
start index.html
```

## Contato

- GitHub: [@Llllggcctrc](https://github.com/Llllggcctrc)

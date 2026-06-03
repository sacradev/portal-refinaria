# 🏭 Portal Refinaria Sacramento

> Portal institucional e de Cadastro de Fornecedores da Refinaria Sacramento — Projeto Acadêmico SENAI

**🔗 [Acesse o projeto ao vivo](https://sacradev.github.io/portal-refinaria/)**

---

## Visão Geral

Esse projeto é um portal institucional fictício que desenvolvi como trabalho acadêmico no SENAI. A ideia era simular o site de uma refinaria de petróleo sediada em Recife, PE — a **Refinaria Sacramento** — com foco em dois objetivos principais: apresentar a empresa de forma institucional e oferecer um formulário de cadastro para fornecedores.

O site tem uma identidade visual bastante pesada e industrial, com galerias de fotos em mosaico, seções de texto intercaladas com imagens de impacto e um formulário completo ao final. Foi um exercício bem interessante porque envolve não só o HTML estrutural, mas também uma CSS organizada em múltiplos arquivos, pensando em separação de responsabilidades desde o começo.

---

## Estrutura do Projeto

O repositório está organizado assim:

```
portal-refinaria/
├── index.html          # Toda a estrutura HTML do portal
├── css/
│   ├── base.css        # Reset, variáveis e estilos globais
│   ├── layout.css      # Grid, seções e posicionamento
│   └── components.css  # Header, formulário, botões e elementos visuais
└── images/
    ├── refinaria-1.jpg
    ├── refinaria-2.jpg
    ├── refinaria-3.jpg
    ├── welder-1.jpg
    ├── truck-1.jpg
    ├── lab-1.jpg
    ├── offshore-1.jpg
    └── safety-1.jpg
```

Dividi o CSS em três arquivos intencionalmente. O `base.css` cuida do reset e das variáveis de cor e tipografia. O `layout.css` controla como as seções se posicionam e se encaixam na página. O `components.css` trata dos detalhes visuais de cada elemento — o header fixo, o formulário, os botões, os cards de imagem. Essa separação ajuda muito na hora de encontrar algo específico pra editar.

---

## Estilos e Layout

A página foi construída em seções bem definidas, e o layout alterna entre mosaicos de galeria e seções de conteúdo em duas colunas. Essa alternância foi proposital — ela cria um ritmo visual que vai quebrando a monotonia enquanto o usuário rola a página.

### Mosaicos de galeria

Usei CSS Grid para criar os mosaicos de 3 fotos. A ideia era que as imagens ocupassem a largura total da tela sem precisar de texto ao lado, funcionando quase como uma transição visual entre os blocos de conteúdo:

```html
<section class="secao-galeria">
  <div class="mosaico-grid">
    <figure><img src="./images/refinaria-1.jpg" alt="..."></figure>
    <figure><img src="./images/refinaria-2.jpg" alt="..."></figure>
    <figure><img src="./images/refinaria-3.jpg" alt="..."></figure>
  </div>
</section>
```

### Seções de conteúdo em duas colunas

As seções de História e Segurança usam um layout de duas colunas com `display: grid`. O que achei legal nessa parte foi inverter o layout na seção de Segurança — enquanto na História a foto fica à esquerda e o texto à direita, na Segurança é o contrário. Para isso usei uma classe modificadora `.container-invertido`:

```html
<!-- História: foto à esquerda, texto à direita -->
<div class="container-grid">
  <figure class="foto-impacto">...</figure>
  <article class="texto-bloco">...</article>
</div>

<!-- Segurança: layout espelhado -->
<div class="container-grid container-invertido">
  <figure class="foto-impacto">...</figure>
  <article class="texto-bloco">...</article>
</div>
```

### Rodapé unificado

Uma das partes que mais gostei de fazer foi unificar o bloco de contato e o formulário de cadastro em um mesmo wrapper no final da página. Os dois ficam lado a lado com um `display: grid`, o que dá uma sensação de que fazem parte de um mesmo bloco de encerramento do site:

```html
<div class="rodape-conteudo-wrapper">
  <footer id="contatos" class="bloco-contato">...</footer>
  <section id="formulario" class="bloco-formulario">...</section>
</div>
```

---

## Funcionalidades

- **Navegação por âncoras** — o header tem links que levam diretamente para cada seção da página (`#home`, `#historia`, `#seguranca`, `#contatos`, `#formulario`)
- **Galerias em mosaico** — dois blocos de 3 fotos cada, ocupando toda a largura da tela
- **Seções institucionais** — "Nossa História" e "Política de Segurança", cada uma com layout de duas colunas e uma foto de impacto
- **Formulário de cadastro de fornecedores** com os seguintes campos:
  - Razão Social e CNPJ (campos de texto obrigatórios)
  - Porte da empresa (radio buttons: Micro, Pequena, Média, Grande)
  - Áreas de atuação (checkboxes: Equipamentos, Logística, Alimentação, Limpeza)
  - Apresentação corporativa (textarea livre)
  - Botão de envio

---

## Tecnologias Utilizadas

- **HTML5** — estrutura semântica com uso de `<header>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`, `<fieldset>` e `<legend>`
- **CSS3** — sem frameworks, tudo escrito à mão, com CSS Grid, Flexbox e variáveis CSS
- **GitHub Pages** — para hospedagem estática do projeto

Não usei nenhum framework JavaScript nem biblioteca externa. O foco foi mesmo dominar HTML e CSS puros, entender a semântica dos elementos e organizar o código de forma legível.

---

## Como Executar

Como é um projeto estático (só HTML e CSS), não precisa instalar nada. Basta clonar o repositório e abrir o arquivo no navegador:

```bash
# Clone o repositório
git clone https://github.com/sacradev/portal-refinaria.git

# Entre na pasta
cd portal-refinaria

# Abra o arquivo no navegador
# Basta dar dois cliques no index.html, ou usar uma extensão como Live Server no VS Code
```

Ou acesse diretamente pelo link do GitHub Pages: **https://sacradev.github.io/portal-refinaria/**

---

## Autor

Desenvolvido por **Victor Sacramento** — Projeto Acadêmico SENAI · 2026

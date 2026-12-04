
# GoldPlay

Plataforma web de streaming desenvolvida com foco em layout responsivo, organização semântica do código e padronização visual, utilizando a metodologia BEM (Block Element Modifier) e variáveis CSS.

## Design no Figma

**Link do Figma:** https://www.figma.com/design/kHbEtykNeOnXZI11K7gs9M/Projeto-GoldPlay?node-id=16-11&t=cw35z6xZzlfUycWs-0

## Estrutura do Projeto

O projeto está organizado de forma a separar páginas, estilos e recursos visuais (assets) em pastas específicas, facilitando a manutenção e a organização do código.

    ├── src/
    │   ├── assets/
    │   │   └── images/
    │   │       ├── footer/
    │   │       │   └── icon-github.svg
    │   │       ├── section_price/
    │   │       │   ├── check-card.svg
    │   │       │   └── Line.svg
    │   │       └── ...
    │   └── pages/
    │       ├── index.html
    │       └── style.css
    └── README.md

## Seções e Funcionalidades Implementadas

### 1. Gêneros Sugeridos (`.genres`)

- Grade responsiva com cards temáticos.
- Adaptação ao redimensionamento e zoom da página.
- Transições suaves utilizando `:hover`.

### 2. Filmes (`.movies`)

- Listagem de filmes em grid fluido.
- Pôsteres responsivos.
- Cantos arredondados.
- Efeito de destaque ao passar o cursor sobre os cards.

### 3. Nossos Diferenciais (`.key-differentiators`)

- Apresentação dos principais diferenciais da plataforma.
- Estrutura modular para organização dos componentes.

### 4. Nossos Planos (`.prices`)

- Cards de assinatura organizados por plano.
- Exibição de títulos e valores.
- Lista de benefícios acompanhada de ícones.
- Botões de chamada para ação (CTA): "Assine já".

### 5. Rodapé (`.footer`)

- Links de apoio e navegação.
- Ícones para complementar a identidade visual.
- Encerramento da página.

## Tecnologias e Boas Práticas

### HTML5
Utilizado para a marcação estrutural das seções e dos componentes da página, garantindo uma organização semântica do conteúdo.

### CSS3
Utilizado para a estilização dos elementos e construção de uma interface responsiva.

### Variáveis CSS (`--*`)
Utilizadas para centralizar e padronizar valores de cores, tamanhos de fonte, pesos e famílias tipográficas, facilitando a manutenção dos estilos.

### CSS Grid e Flexbox
Utilizados para organizar as grades de cards, distribuir elementos e realizar o alinhamento interno dos componentes.

### Metodologia BEM (Block Element Modifier)
Aplicada para padronizar a nomenclatura das classes CSS, utilizando o formato `.bloco__elemento--modificador`, reduzindo conflitos de estilos e facilitando a manutenção do código.

### Git e GitHub
Utilizados para o controle de versão e gerenciamento do projeto, com mensagens de commit semânticas:

- `feat`: implementação de novas funcionalidades.
- `style`: alterações de formatação e estilização.
- `refactor`: melhorias na estrutura e organização do código.
- `fix`: correção de problemas e bugs.

## Objetivo do Projeto

Desenvolver uma interface web para uma plataforma de streaming, aplicando conceitos de desenvolvimento Front-end, responsividade, organização semântica, padronização de estilos e boas práticas de programação.

---

**Desenvolvido como projeto de prática em desenvolvimento Front-end.**

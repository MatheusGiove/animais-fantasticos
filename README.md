# Animais Fantásticos

Projeto de estudo desenvolvido para praticar JavaScript vanilla moderno, com foco em manipulação do DOM, consumo de APIs, módulos ES6 e boas práticas de desenvolvimento front-end.

## Sobre o Projeto

Site fictício sobre animais, criado para aprendizado de JavaScript. Cada funcionalidade da página foi implementada como um módulo independente, explorando diferentes conceitos da linguagem.

## Funcionalidades

- **Menu mobile responsivo** — abre e fecha com detecção de clique fora do elemento
- **Menu com dropdown** — submenu com detecção de clique externo
- **Scroll suave** — navegação âncora com scroll animado
- **Animação por scroll** — seções ganham classe CSS ao entrarem na viewport
- **Tabs de animais** — navegação entre descrições com animações de entrada
- **Accordion (FAQ)** — perguntas e respostas com toggle
- **Slide/Carrossel** — slide com suporte a drag (mouse e touch), setas de navegação e thumbnails como controle personalizado
- **Modal de login** — abre/fecha com clique no botão ou fora da área do modal
- **Tooltip** — tooltip dinâmico que segue o cursor, lido do atributo `aria-label`
- **Fetch de animais (API local)** — busca dados do arquivo `animaisapi.json` e renderiza a seção de números com animação de contagem
- **Fetch do preço do Bitcoin** — busca o preço atual da API Blockchain e exibe quanto BTC equivale a R$1.000
- **Indicador de horário de funcionamento** — verifica dia da semana e horário atual para indicar se está aberto
- **Debounce** — utilitário para limitar execuções em eventos de alta frequência (scroll, resize)

## Tecnologias e Ferramentas

- HTML5 semântico
- CSS3 / Sass (`.scss`)
- JavaScript ES6+ (módulos, async/await, classes, arrow functions)
- Webpack 5 (bundle e build)
- Babel (transpilação para compatibilidade cross-browser)
- ESLint com config Airbnb Base + Prettier

## Estrutura de Arquivos

```
animais-fantásticos/
├── index.html
├── css/
│   ├── sass/
│   │   └── style.scss
│   └── style.css
├── js/
│   ├── script.js          # Entry point (pré-bundle)
│   ├── main.js            # Bundle gerado pelo Webpack
│   └── modules/
│       ├── accordion.js
│       ├── animaNumeros.js
│       ├── debounce.js
│       ├── dropdown-menu.js
│       ├── fetchAnimais.js
│       ├── fetchBitcoin.js
│       ├── horarioAbertura.js
│       ├── menuMobile.js
│       ├── modal.js
│       ├── navTab.js
│       ├── outsideClick.js
│       ├── scrollAnima.js
│       ├── scrollSuave.js
│       ├── slide.js
│       ├── slideNav.js
│       └── tooltip.js
├── img/
├── animaisapi.json
├── webpack.config.js
└── package.json
```

## Como Executar

**Pré-requisito:** Node.js instalado.

```bash
# Instalar dependências
npm install

# Modo desenvolvimento (com watch)
npm run dev

# Build de produção
npm run build
```

Abra o `index.html` em um servidor local (ex: extensão Live Server no VS Code).

## Conceitos Praticados

- Programação orientada a objetos com classes ES6
- Módulos ES6 (`import`/`export`)
- Requisições assíncronas com `fetch`, `async/await` e Promises
- Manipulação do DOM e eventos
- MutationObserver para reagir a mudanças de atributos
- Padrão de módulo com método `init()`
- Encapsulamento de lógica por responsabilidade
- Configuração de tooling (Webpack, Babel, ESLint)

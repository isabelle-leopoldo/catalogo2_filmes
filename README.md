# 🎬 Catálogo de Filmes

![HTML5](https://shields.io)
![CSS3](https://shields.io)
![Acessibilidade](https://shields.io)
![Metodologia BEM](https://shields.io)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado no curso de **Desenvolvimento de Sistemas**, com o objetivo de consolidar os fundamentos do desenvolvimento front-end moderno.

A aplicação consiste em uma vitrine digital interativa de filmes e lançamentos, reunindo informações detalhadas, pôsteres, trailers incorporados e sinopses narradas em áudio. O catálogo apresenta 3 filmes em destaque (**Ursinho Pooh: O Dia dos Namorados**, **A Queda** e **Duna**) e 1 grande lançamento (**Cara-de-Barro**), projetado com foco em organização estrutural, código limpo, acessibilidade web e arquitetura CSS escalável.

---

## 2. O que o Projeto Faz

A página organiza o acervo cinematográfico em duas seções principais (**Filmes em Alta 2026** e **Próximos Lançamentos**), oferecendo uma experiência completa de consulta:

* **Listagem Estruturada:** Tabelas organizadas contendo pôster, título, data de lançamento, elenco/dubladores, sinopse escrita e período estimado em cartaz.
* **Multimídia Integrada:** Players de vídeo embutidos (`<iframe>`) para assistir aos trailers diretamente na página e players de áudio locais (`.mp3`) com a narração das sinopses geradas por Inteligência Artificial.
* **Organização de Diretórios:** Separação clara de responsabilidades entre marcação, estilos modulares e arquivos de mídia.

---

## 3. Tecnologias, Ferramentas e Tomada de Decisão

### Tecnologias e Ferramentas Utilizadas
* **HTML5:** Estruturação semântica e acessível do conteúdo.
* **CSS3:** Estilização modular dividida em `reset.css`, `design_system.css` (variáveis `:root`) e `style.css` com metodologia **BEM**.
* **Node.js / NPM:** Inicialização e gerenciamento de metadados do projeto (`package.json`).
* **Git & GitHub:** Controle de versão utilizando Commits Semânticos.
* **Ferramentas de Apoio:** **The Movie Database (TMDb)** para consulta de dados e pôsteres (`.png`), **YouTube** para incorporação dos trailers, **Inteligência Artificial (Text-to-Speech)** para gerar a narração em áudio (`.mp3`) das sinopses e **Markdown Live Preview** para validar esta documentação.

### Por que escolhi construir com base nativa?
Optei por desenvolver este projeto utilizando **HTML5 e CSS3 puros**, sem depender de frameworks ou bibliotecas externas, por três motivos estratégicos:
1. **Domínio dos Fundamentos:** Construir tabelas complexas, layouts e um sistema de design do zero garante entendimento real de como o navegador renderiza cada elemento.
2. **Performance e Leveza:** Sem o peso de pacotes terceiros, o carregamento é instantâneo e o código permanece enxuto e fácil de auditar.
3. **Manutenibilidade com BEM:** A combinação de variáveis CSS nativas com a nomenclatura **BEM (Block, Element, Modifier)** evita conflitos de especificidade e facilita futuras expansões no catálogo.

---

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

A qualidade do código foi priorizada desde a estruturação da marcação até a experiência para usuários de tecnologias assistivas:

* **HTML5 Semântico:** Substituí marcações genéricas por tags com significado real para navegadores e motores de busca (SEO), como `<header>`, `<main>`, `<section>` e `<footer>`, além da `<meta name="description">` e hierarquia lógica de títulos (`<h1>` e `<h2>`).
* **Tabelas Acessíveis:** Utilizei `<table>`, `<thead>`, `<tbody>` e o atributo `scope="col"` nos cabeçalhos (`<th>`) para associar corretamente cada coluna aos seus respectivos dados.
* **Atributos `aria-label` e `alt`:** Adicionei descrições explícitas com `aria-label` nas seções, tabelas, players de vídeo (`<iframe>`) e controles de áudio (`<audio>`), além de textos alternativos (`alt`) descritivos em todos os pôsteres, garantindo navegação clara para leitores de tela.

---

## 5. Estrutura de Diretórios e Como Executar Localmente

### Estrutura do Projeto
```text
CATALOGO2_FILMES/
├── src/
│   ├── audio/             # Arquivos de narração das sinopses (.mp3)
│   ├── css/               # Folhas de estilo (reset.css, design_system.css, style.css)
│   └── img/               # Pôsteres dos filmes (.png)
├── index.html             # Página principal da aplicação
├── package.json           # Configurações e metadados do projeto
└── README.md              # Documentação do projeto
```

### Passo a Passo para Executar
1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```
2. **Acesse a pasta e abra no VS Code:**
   ```bash
   cd nome-do-repositorio
   ```
3. **Instale a extensão Live Server no VS Code:**
   * Clique no ícone de **Extensões** na barra lateral esquerda (ou pressione `Ctrl + Shift + X`).
   * Pesquise por **Live Server** (de *Ritwick Dey*) e clique em **Install**.
4. **Execute a aplicação:**
   * Abra o arquivo `index.html` na raiz do projeto e clique em **"Go Live"** no canto inferior direito do VS Code (ou clique com o botão direito no código e escolha *"Open with Live Server"*).

### Convenção de Commits Utilizada
* `feat:` Adição de novas funcionalidades ou conteúdos.
* `fix:` Correção de bugs ou ajustes de estrutura e caminhos.
* `refactor:` Refatoração de código sem alteração visual.
* `style:` Ajustes de formatação e estilização CSS.
* `chore:` Tarefas de manutenção, documentação e organização de arquivos.

---

## 6. Contato

Fique à vontade para entrar em contato, acompanhar minha evolução ou trocar ideias sobre desenvolvimento front-end:

* **LinkedIn:** [https://linkedin.com](https://linkedin.com)
* **GitHub:** [https://github.com](https://github.com)
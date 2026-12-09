# catalogo_de_filmes
Catalogo de filmes em tabela

🎬 Catálogo de Filmes 2026

Uma aplicação web desenvolvida para exibir um catálogo interativo de filmes e lançamentos de 2026, reunindo informações detalhadas, pôsteres, trailers incorporados e sinopses narradas em áudio.

📋 Sobre o Projeto

O Catálogo de Filmes foi construído seguindo boas práticas de desenvolvimento front-end, organização de diretórios e versionamento. O objetivo é apresentar 3 filmes em destaque (Toy Story 5, Devoradores de Estrelas e Tipo Irmãs) e 1 grande lançamento (Homem-Aranha: Um Novo Dia), proporcionando uma experiência completa com recursos visuais e auditivos.

✨ Funcionalidades

Listagem Estruturada: Tabelas organizadas contendo pôster, título, data de lançamento, elenco/dubladores, sinopse escrita e período em cartaz.

Multimídia Integrada: Players de vídeo (YouTube) para exibição dos trailers oficiais e players de áudio locais (.mp3 e .ogg) com a narração das sinopses geradas por Inteligência Artificial.

Acessibilidade e Semântica: Uso de tags semânticas do HTML5 (<header>, <main>, <table>, <thead>, <tbody>, <tfoot>), atributos scope e descrições aria-label para tecnologias assistivas.

Estilização Modular: CSS organizado com variáveis de Design System (:root), reset de estilos e nomenclatura baseada na metodologia BEM (Block, Element, Modifier).

🛠️ Tecnologias, Ferramentas e Links Utilizados

HTML5: Estruturação semântica e acessível do conteúdo.

CSS3: Estilização modular, variáveis CSS e metodologia BEM.

Git & GitHub: Controle de versão utilizando Commits Semânticos (feat:, fix:, refactor:, style:, chore:).

Node.js / npm: Inicialização e gerenciamento de metadados do projeto (package.json).

The Movie Database (TMDb): Consulta de dados oficiais, pôsteres, sinopses, datas e elenco das produções.

Placehold: API utilizada para geração de imagens de marcação/layout durante o desenvolvimento.

YouTube: Hospedagem e incorporação (<iframe>) dos trailers oficiais dos filmes.

Inteligência Artificial (Text-to-Speech): Ferramenta utilizada para transcrever e gerar a narração em áudio das sinopses.

Markdown Live Preview: Ferramenta utilizada para visualização e validação em tempo real da documentação em Markdown.

📁 Estrutura de Diretórios

catalogo-de-filmes/
├── _DOC/
│   └── proj_catalogo_filmes.txt   # Anotações, rascunhos e registros de apoio
├── src/
│   ├── audio/                     # Arquivos de narração das sinopses (.mp3 / .ogg)
│   ├── css/                       # Folhas de estilo modularizadas (reset, variáveis, BEM)
│   ├── img/                       # Pôsteres dos filmes (.webp)
│   └── index.html                 # Página principal da aplicação
├── package.json                   # Configurações e metadados do projeto
└── README.md                      # Documentação do projeto


🚀 Como Baixar e Executar o Projeto Localmente

Siga os passos abaixo para rodar o projeto na sua máquina:

Clone o repositório:

git clone https://github.com/seu-usuario/nome-do-repositorio.git


Acesse a pasta do projeto:

cd nome-do-repositorio


Verifique os arquivos:
Certifique-se de que as pastas src/img e src/audio contêm as mídias referenciadas no arquivo index.html.

Execute a aplicação:

Opção 1 (Direto no navegador): Navegue até a pasta src/ e dê um duplo clique no arquivo index.html para abri-lo no seu navegador padrão.

Opção 2 (Via VS Code Live Server): Abra a pasta do projeto no Visual Studio Code, clique com o botão direito sobre src/index.html e selecione "Open with Live Server".

📌 Convenção de Commits

Este projeto segue o padrão de Commits Semânticos:

feat: Adição de novas funcionalidades ou conteúdos.

fix: Correção de bugs ou ajustes de estrutura/caminhos.

refactor: Refatoração de código sem alteração visual.

style: Ajustes de formatação e estilização CSS.

chore: Tarefas de manutenção, documentação e organização de arquivos.

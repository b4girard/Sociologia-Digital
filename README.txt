# Sociologia Digital
## Galeria Digital de Obras e Produções

### Sobre o projeto

O Sociologia Digital é um projeto voltado à divulgação científica e à aproximação entre tecnologia, conhecimento e sociedade.

Este repositório contém o desenvolvimento de um site que funciona como uma galeria digital, permitindo que o público conheça as obras e produções vinculadas ao projeto.

A plataforma foi pensada para facilitar o acesso às informações, imagens e recursos de audiodescrição das obras, inclusive por meio de QR Codes.

### Objetivos

- Apresentar as obras e produções do Sociologia Digital.
- Reunir informações sobre autores, anos, técnicas e descrições das obras.
- Disponibilizar recursos de audiodescrição.
- Facilitar o acesso ao conteúdo por dispositivos móveis.
- Ampliar as possibilidades de divulgação e interação com o público.

### Tecnologias utilizadas

- HTML
- CSS
- JavaScript

### Funcionalidades

- Galeria de obras.
- Página dinâmica de detalhes de cada obra.
- Exibição de imagens e informações descritivas.
- Suporte a arquivos de audiodescrição.
- Estrutura responsiva para dispositivos móveis.
- Acesso ao conteúdo por QR Code, após a publicação do site.

---

## Documentação técnica

### 1. Estrutura de pastas

```text
/SociologiaDigital
│
├── index.html
├── obra.html
│
├── css/
│   ├── style.css
│   ├── home.css
│   └── obra.css
│
├── js/
│   ├── obras.js
│   ├── home.js
│   └── obra.js
│
└── assets/
    ├── logo/
    ├── imagens/
    ├── audio/
    └── icons/
```

**Arquivos principais:**

- `index.html`: página inicial da galeria.
- `obra.html`: página dinâmica de detalhes das obras.
- `style.css`: estilos globais.
- `home.css`: estilos da página inicial.
- `obra.css`: estilos da página de detalhes.
- `obras.js`: contém os dados das obras.
- `home.js`: lógica da página inicial.
- `obra.js`: lógica da página de detalhes.

### 2. Organização dos arquivos de mídia

Os arquivos de mídia devem ser armazenados nas seguintes pastas:

**Imagens — `assets/imagens/`**

Armazena as imagens das obras. Os nomes dos arquivos devem corresponder aos caminhos definidos em `js/obras.js`.

Formatos recomendados: JPG e PNG.

**Áudios — `assets/audio/`**

Armazena os arquivos de audiodescrição das obras. A configuração original utiliza arquivos MP4.

**Logo — `assets/logo/`**

A logo deve ser salva com o nome `logo.png`.

**Ícones — `assets/icons/`**

Pasta destinada a ícones adicionais, quando necessários.

### 3. Como adicionar ou editar obras

As informações das obras são organizadas no arquivo `js/obras.js`.

Cada obra possui uma estrutura semelhante a esta:

```javascript
{
    id: "exemplo",
    titulo: "Título",
    autor: "Autor",
    ano: "Ano",
    tecnica: "Técnica",
    descricaoVisual: "Texto da descrição...",
    imagem: "caminho/da/imagem.jpg",
    audio: "caminho/do/audio.mp4"
}
```

Para atualizar uma obra, basta modificar as informações correspondentes, mantendo a estrutura dos campos.

Os caminhos das imagens e dos áudios devem corresponder aos arquivos existentes nas respectivas pastas.

### 4. Acesso por QR Code

O site foi planejado para permitir o acesso às obras por meio de QR Codes.

Para utilizar esse recurso, será necessário hospedar o site e gerar QR Codes direcionados à URL pública da página inicial ou das páginas específicas das obras.

### 5. Publicação

Atualmente, o projeto está armazenado no GitHub e ainda não possui uma versão publicada para acesso público.

A hospedagem poderá ser realizada futuramente por meio de um serviço compatível com sites estáticos.

---

## Sobre o desenvolvimento

Este repositório reúne a implementação da galeria digital do projeto Sociologia Digital, utilizando tecnologias de desenvolvimento web para organizar e apresentar suas obras e produções.

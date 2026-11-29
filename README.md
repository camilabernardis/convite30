# 🎉 30th Birthday 90s Invite — Personal Web Project
*[Leia em Português](#-convite-de-aniversário-de-30-anos-anos-90--projeto-pessoal)*

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%26%20CSS3-orange)
![Type](https://img.shields.io/badge/Project-Personal%20Web%20Invite-blue)
![Workflow](https://img.shields.io/badge/Workflow-AI--Assisted%20%26%20Community-purple)

Interactive personal web invitation built for a **30th birthday celebration** themed around **90s nostalgia** (*"30 a idade do sucesso"*), combining HTML5, CSS3, video, GIFs, and classic pop-culture imagery into a shareable digital invite. Created while learning front-end fundamentals with support from ChatGPT and developer forums like StackOverflow.

[![Access live project](https://img.shields.io/badge/🌐_Access_Repository-8257e5?style=for-the-badge&labelColor=1a1a1a)](https://camilabernardis.github.io/convite30/)

---

## 📊 Project Impact & Metrics

- **100% Custom Digital Invite:** Replaced static invite text with a multi-section web page featuring an introductory video (`30anos.mp4`), event details, rules/what-to-bring sections, location card (`convite.png`), and RSVP graphic (`vem.jpg`).
- **Positive Guest Reception:** Well-received by guests, earning plenty of compliments for its nostalgic 90s aesthetic and playful tone.
- **Responsive Viewport Sizing:** Uses fluid percentages (`width: 100%`, `max-width: 80%`, `max-width: 70%`, `max-width: 50%`), `display: flex`, and a viewport meta tag (`width=device-width, initial-scale=1`) to adapt across screens.
- **Zero Infrastructure Cost:** Self-contained static HTML5 and CSS3 files with local media assets and zero external framework overhead.

---

## 🧩 Context & Problem Solved

Sending a plain text message for a milestone 30th birthday party can feel generic when the celebration has a strong nostalgic theme and specific practical details for guests to check before arriving.

**The Solution:** Built a custom HTML and CSS web page themed around the 1990s (*"Cami trintou"*) that presents the video prompt, party rules, drink/swimwear reminders, location visual, and confirmation prompt in an engaging, memorable format.

---

## ✨ Key Features

- 🔊 **Intro Video & Audio Prompt:** Displays a *"Aumente o som!"* header above a responsive `<video>` element (`30anos.mp4`) configured with `controls`, `autoplay`, `loop`, `muted`, and `playsinline`.
- 🎂 **90s Nostalgia & Theme Elements:** Combines notebook-styled blocks (`cadernoo.png`), fixed background imagery (`background-attachment: fixed`), cursive typography, and nostalgic visuals (*Júlio Cocoricó*, *Buffy*, *Blossom*, *Friends* GIF, and *SMS* imagery).
- 📋 **Party Rules & Guest Guidance:** Clearly highlights event rules, what to bring (alcoholic drinks and swimwear), host-covered barbecue note, and RSVP call-to-action (`vem.jpg`).
- 📱 **Flex & Fluid Image Layout:** Uses `display: flex` inside `#imagens-container` alongside percentage-based widths and margins for layered media placement.

---

## 🛠️ Tech Stack & Workflow

- **Front-end:** HTML5, CSS3 (`flexbox`, fixed background attachment, percentage sizing, custom IDs)
- **Media Assets:** Local video (`30anos.mp4`), GIF (`friends-monica.gif`), and images (`cadernoo.png`, `convite.png`, `vem.jpg`, and themed graphics)
- **Learning & Problem-Solving Workflow:** Built while actively learning web development fundamentals, combining **ChatGPT** guidance, **StackOverflow** and web forum research, and iterative browser testing.

---

## 🧠 Technical Challenges Overcome (Troubleshooting)

1. **Manipulating & Positioning Images and Media:** Adjusting image sizes, margins, and side-by-side placement (`#imagens-container` with `display: flex` and per-image sizing rules) took trial and error while learning CSS layout behavior; consulting **ChatGPT** and online forums such as **StackOverflow** helped resolve layout and rendering issues.
2. **Mobile Video Autoplay Compatibility:** Configuring `<video>` with `autoplay`, `loop`, `muted`, and `playsinline` alongside `<meta name="viewport" content="width=device-width, initial-scale=1">` addressed mobile browser restrictions around embedded video playback and scaling.
3. **Balancing Nostalgic Styling with Readability:** Pairing a fixed background image (`background-attachment: fixed`) and `cadernoo.png` textures with `cursive` headings and centered/offset blocks required iterative visual checks so the invite remained readable and fun for guests.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/camilabernardis/convite-30-anos.git
   ```

2. Navigate to the project directory:
   ```bash
   cd convite-30-anos
   ```

3. Open `index.html` directly in your browser, or start a local HTTP server:
   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser (if using the local server).

---

## 👩‍💻 Author

Developed by **Camila Bernardis** — Systems Analysis and Development Student (FATEC SJC)

---

# 🎉 Convite de Aniversário de 30 Anos (Anos 90) — Projeto Pessoal
*[Read in English](#-30th-birthday-90s-invite--personal-web-project)*

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%26%20CSS3-orange)
![Type](https://img.shields.io/badge/Projeto-Convite%20Web%20Pessoal-blue)
![Workflow](https://img.shields.io/badge/Workflow-IA%20%26%20F%C3%B3runs-purple)

Projeto web pessoal desenvolvido para criar um **convite personalizado de aniversário de 30 anos** com temática dos **anos 90** (*"30 a idade do sucesso"*), reunindo HTML5, CSS3, vídeo, GIF e referências visuais nostálgicas em uma página compartilhável. Feito enquanto ainda estava aprendendo grande parte dos fundamentos de programação, com apoio do ChatGPT e de fóruns na internet como o StackOverflow.

[![Acessar Projeto ao Vivo](https://img.shields.io/badge/Acessar_Projeto%20ao%20Vivo-8257e5?style=for-the-badge&labelColor=1a1a1a)](https://camilabernardis.github.io/convite30/)

---

## 📊 Impacto e Métricas do Projeto

- **Convite Web 100% Personalizado:** Substituiu um convite comum por uma página com chamada de som, vídeo (`30anos.mp4`), regras e orientações aos convidados, arte do convite (`convite.png`) e confirmação (`vem.jpg`).
- **Ótima Recepção dos Convidados:** O convite funcionou na prática e recebeu muitos elogios pelo clima nostálgico dos anos 90 e pela criatividade.
- **Dimensionamento com Unidades Relativas e Flex:** Utiliza larguras percentuais (`width: 100%`, `max-width: 80%`, `max-width: 70%`, `max-width: 50%`), `display: flex` e `meta viewport` (`width=device-width, initial-scale=1`) para adaptação às telas.
- **Custo Zero de Infraestrutura:** Estrutura estática em HTML5 e CSS3 com arquivos locais, sem necessidade de frameworks ou servidor complexo.

---

## 🧩 Contexto e Problema Resolvido

Um convite de texto simples pode passar despercebido quando o objetivo é entrar no clima de uma festa de 30 anos temática dos anos 90 e reunir informações importantes (o que levar, regras e confirmação) em um único link.

**A Solução:** Desenvolvi um convite em HTML e CSS com identidade dos anos 90 (*"Cami trintou"*), organizando o vídeo de abertura, os blocos com fundo de caderno (`cadernoo.png`), os recados aos convidados, o local e a confirmação de presença em uma experiência interativa.

---

## ✨ Funcionalidades Principais

- 🔊 **Chamada de Áudio e Vídeo Integrado:** Exibe o título *"Aumente o som!"* com player de vídeo (`30anos.mp4`) configurado com `controls`, `autoplay`, `loop`, `muted` e `playsinline`.
- 🎂 **Estética Anos 90 e Referências Visuais:** Reúne fundo fixo (`background-attachment: fixed`), textura de caderno (`cadernoo.png`), fonte `cursive` e imagens temáticas (*Júlio Cocoricó*, *Buffy*, *Blossom*, GIF de *Friends* e imagem de *SMS*).
- 📋 **Regras e Orientações da Festa:** Apresenta o clima da comemoração, indicação de bebida e traje de banho, aviso de carne por conta da casa e imagem de confirmação (`vem.jpg`).
- 📱 **Organização Visual em CSS:** Combina `display: flex` em `#imagens-container` com porcentagens e margens personalizadas para posicionar imagens e blocos.

---

## 🛠️ Stack Tecnológica e Workflow

- **Front-end:** HTML5, CSS3 (`flexbox`, `background-attachment: fixed`, medidas percentuais, seletores por ID)
- **Mídia e Assets:** Vídeo (`30anos.mp4`), GIF (`friends-monica.gif`) e imagens (`cadernoo.png`, `convite.png`, `vem.jpg` e artes temáticas)
- **Aprendizado e Pesquisa:** Desenvolvido durante o aprendizado inicial de programação, unindo consultas ao **ChatGPT**, pesquisas em fóruns como **StackOverflow** e testes visuais até alcançar o resultado idealizado.

---

## 🧠 Desafios Técnicos Superados (Troubleshooting)

1. **Manipulação e Posicionamento de Imagens:** Ajustar tamanhos, margens laterais e agrupamento de imagens (`#imagens-container` com `display: flex` e regras específicas para cada imagem) gerou dificuldades iniciais por ainda estar aprendendo CSS. Pesquisas em fóruns como o **StackOverflow** e o apoio do **ChatGPT** ajudaram a resolver os ajustes visuais.
2. **Reprodução de Vídeo e Responsividade Mobile:** Configurar o `<video>` com `autoplay`, `loop`, `muted` e `playsinline` junto à tag `viewport` (`width=device-width, initial-scale=1`) ajudou a lidar com o comportamento do player e do layout em telas móveis.
3. **Equilíbrio entre Temática Visual e Legibilidade:** Combinar fundo fixo, imagem de caderno (`cadernoo.png`), fonte cursiva e elementos centralizados ou deslocados exigiu vários ajustes até deixar o convite funcional e fiel à ideia original.

---

## 🚀 Como Executar Localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/camilabernardis/convite-30-anos.git
   ```

2. Acesse o diretório:
   ```bash
   cd convite-30-anos
   ```

3. Abra o arquivo `index.html` diretamente no navegador, ou inicie um servidor HTTP local:
   ```bash
   python3 -m http.server 8000
   ```

4. Abra `http://localhost:8000` no navegador (caso opte pelo servidor local).

---

## 👩‍💻 Autoria

Desenvolvido por **Camila Bernardis** — Analista e Desenvolvedora de Sistemas (FATEC SJC)

<p align="center">
  <img src="./apps/landing/public/img/fotoheader/logo.png" alt="Logo Florável" height="72" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./docs/logo-proa.png" alt="Logo Instituto PROA" height="72" />
</p>

<h1 align="center">🌸 Florável — Front-end & Design System</h1>

<p align="center">
  <em>“Quando nasce um bebê, todos os olhares se voltam para ele. Mas quem olha para a mãe?”</em><br />
  Ecossistema web e PWA de acolhimento perinatal, saúde emocional materna (B2C) e impacto corporativo ESG (B2B), desenvolvido no <strong>Instituto PROA</strong> para o <strong>Demo Day</strong>.
</p>

<p align="center">
  <a href="https://www.floravel.com.br"><strong>🌐 Acessar Plataforma</strong></a> &nbsp;·&nbsp;
  <a href="https://mae.floravel.com.br"><strong>🤱 Espaço da Mãe (PWA)</strong></a> &nbsp;·&nbsp;
  <a href="https://psicologo.floravel.com.br"><strong>🩺 Portal do Terapeuta</strong></a> &nbsp;·&nbsp;
  <a href="https://rh.floravel.com.br"><strong>🏢 Dashboard RH (B2B)</strong></a> &nbsp;·&nbsp;
  <a href="https://linktr.ee/floraveloficial"><strong>🔗 Linktree</strong></a>
</p>

---

## 📑 Índice (Ordem de Leitura)

1. [🌐 Portais & Canais Oficiais](#-portais--canais-oficiais)
2. [🧭 Missão, Visão e Valores](#-missão-visão-e-valores)
3. [💔 O Problema, Pesquisa & Os 3 Pilares](#-o-problema-pesquisa--os-3-pilares)
4. [🎨 Design System, Cores, Tipografia & Acessibilidade](#-design-system-cores-tipografia--acessibilidade)
5. [⚙️ Como o Front-end Funciona (Arquitetura & Fluxos)](#️-como-o-front-end-funciona-arquitetura--fluxos)
6. [📁 Estrutura de Pastas do Monorepo](#-estrutura-de-pastas-do-monorepo)
7. [🛠️ Stack Tecnológica](#️-stack-tecnológica)
8. [🚀 Como Rodar Localmente, Build & Testes](#-como-rodar-localmente-build--testes)
9. [👥 Equipe Florável](#-equipe-florável)
10. [🙏 Agradecimentos](#-agradecimentos)

---

## 🌐 Portais & Canais Oficiais

| Canal / Portal | Endereço Oficial | Função no Ecossistema |
| :--- | :--- | :--- |
| 🌸 **Landing Page & Auth** | [www.floravel.com.br](https://www.floravel.com.br) | Apresentação institucional, login unificado, cadastro, confirmação de e-mail e recuperação de senha |
| 🤱 **Espaço da Mãe (PWA)** | [mae.floravel.com.br](https://mae.floravel.com.br) | Diário emocional, triagem EPDS, rodas de conversa, Lojinha de Flores e cartas corporativas ao RH |
| 🩺 **Portal do Terapeuta** | [psicologo.floravel.com.br](https://psicologo.floravel.com.br) | Gestão de agenda, sala de acolhimento ao vivo, mães atendidas e selos de credibilidade CRP |
| 🏢 **Dashboard RH (B2B)** | [rh.floravel.com.br](https://rh.floravel.com.br) | Gestão de licenças corporativas, cartas das colaboradoras e relatórios com K-Anonimato ($K \ge 5$) |
| ⚙️ **API Back-end** | [Daniellramos09/floravel-backend-api](https://github.com/Daniellramos09/floravel-backend-api) | Núcleo RESTful em Java 21 + Spring Boot na AWS EC2 |
| 📸 **Redes & Links** | [Linktree](https://linktr.ee/floraveloficial) · [Instagram](https://www.instagram.com/floravel_oficial/) · [LinkedIn](https://www.linkedin.com/company/flor%C3%A1vel/) | Canais oficiais da marca |

---

## 🧭 Missão, Visão e Valores

| Pilar Institucional | Diretriz |
| :--- | :--- |
| **🎯 Missão** | Acolher emocionalmente gestantes e puérperas com escuta qualificada, ferramentas acessíveis de autoconhecimento e conexão segura com psicólogas perinatais verificadas pelo CRP. |
| **🔭 Visão** | Tornar o cuidado emocional materno um padrão acessível no Brasil — unindo famílias, profissionais de saúde mental e empresas comprometidas com bem-estar e impacto social (ESG). |
| **💚 Valores** | **Acolhimento sem julgamentos** · **Ética clínica e sigilo (CFP & LGPD)** · **Acessibilidade real para todas** · **Ciência com humanidade (zero robô terapeuta)** · **Transparência e impacto mensurável**. |

---

## 💔 O Problema, Pesquisa & Os 3 Pilares

Na gestação e no puerpério, **todos olham para o bebê, mas quase ninguém olha para a mãe**. Por trás dos sorrisos esperados pela sociedade, milhares de mulheres enfrentam solidão, culpa, exaustão e depressão pós-parto em silêncio — muitas vezes sem rede de apoio e sem condições financeiras para buscar terapia.

Em uma das entrevistas com nossa persona, ouvimos um relato que resume essa invisibilidade: **ela procurou o hospital diversas vezes passando mal, mas em todas ouvia a mesma resposta automática de que “era apenas da gravidez”. Somente na terceira ida descobriu que estava com COVID-19.**

Para validar essa dor em campo no **Instituto PROA**:
* **👩🏾🍼 150 respostas de mães:** relatando falta de escuta, medo de julgamento e barreiras financeiras para buscar apoio.
* **🧠 Entrevistas com psicólogos(as):** validando o rigor ético do **CFP** (Resoluções nº 010/2005 e 011/2018), a triagem **EPDS** e a necessidade de um espaço exclusivamente humano.

### 🌱 Os 3 Pilares da Florável
* **🌸 Acolher:** Um espaço seguro com conteúdos confiáveis, acolhimento sem julgamentos, canal de denúncias e comunicação direta com o RH no plano Corporate.
* **🌿 Perceber:** Diário emocional, mapa de humor e triagem pela **Escala de Edimburgo (EPDS)** com encaminhamento imediato para **CVV 188 / SAMU 192** em sinais de risco.
* **🤝 Conectar:** Rodas de conversa, comunidade solidária, **Clube & Lojinha de Flores** e conexão direta com psicólogas verificadas pelo CRP.

---

## 🎨 Design System, Cores, Tipografia & Acessibilidade

O visual da Florável nasce de uma camada compartilhada em [`packages/shared/src/styles/floravel-ui.css`](./packages/shared/src/styles/floravel-ui.css), importada pelos **4 portais** para garantir identidade única, contraste WCAG AA e conforto visual para mães em momentos de cansaço ou vulnerabilidade.

### 1. Paleta de Cores (Tokens Semânticos)

| Token CSS | Hex | Aplicação na Interface |
| :--- | :--- | :--- |
| `--fl-canvas` | `#FCF7F9` | Fundo principal rosado suave (menos fadiga ocular que branco puro) |
| `--fl-paper` | `#FFFDFC` | Superfície de cards, modais e painéis elevados |
| `--fl-linen` | `#F5ECE3` | Superfície quente secundária (cards de destaque e apoio) |
| `--fl-blush` / `--fl-blush-deep` | `#F4DDE5` · `#E8A9BB` | Acolhimento, estados ativos e destaques afetivos da marca |
| `--fl-forest` / `--fl-forest-deep` | `#294D33` · `#1F3A27` | Ações primárias, títulos principais e confiança clínica |
| `--fl-sage` | `#516B55` | Textos secundários e rótulos de apoio |
| `--fl-ink` / `--fl-ink-soft` | `#2B2829` · `#5A5254` | Leitura principal em alto contraste |
| `--color-warning` | `#B07D48` | Alertas em tom areia/terra (substitui o amarelo genérico) |
| `--color-error` | `#9A3D4C` | Erros e ações destrutivas em rosa vinho (sem alarme agressivo) |
| `--color-success` | `#3B6845` | Confirmações em verde botânico |

### 2. Tipografia
* **Títulos & Voz Editorial — `Fraunces`:** serifa orgânica com curvas suaves que transmite acolhimento humano em cabeçalhos, boas-vindas e seções de reflexão.
* **Interface & Leitura — `DM Sans` / `Plus Jakarta Sans`:** sans-serif geométrica de alta legibilidade em formulários, tabelas numéricas (`tabular-nums`), cards e menus laterais.

### 3. Regras de Componentes & Superfícies
* **Raios consistentes:** controles e botões usam `--fl-r-control` (`10px`), cards usam `--fl-r-card` (`14px`) e modais/painéis usam `--fl-r-panel` (`18px`).
* **Profundidade tátil:** sombras quentes puxadas para o verde (`--fl-shadow-rest`, `--fl-shadow-raised`, `--fl-shadow-float`), sem halos artificiais.
* **Movimento respeitoso:** todas as transições obedecem `prefers-reduced-motion` e a classe `.reduce-motion`.

### 4. Acessibilidade Integrada & PWA
* **Barra de Acessibilidade nos Portais:** ajuste dinâmico de tamanho de fonte (`A-` / `A+`), filtros de daltonismo, guia de leitura, modo de espaçamento expandido e **Ouvir Tela** (leitura em voz alta).
* **PWA Instalável (`apps/mae` e `apps/psicologo`):** manifesto Web + Service Worker (`vite-plugin-pwa`) permitindo instalar o **Espaço da Mãe** direto no celular Android/iOS pelo navegador.

---

## ⚙️ Como o Front-end Funciona (Arquitetura & Fluxos)

```mermaid
flowchart LR
    U["Usuárias\n(Mães, Terapeutas, RH)"] --> L["www.floravel.com.br\n(apps/landing)"]
    L -->|"Login único + #auth=JWT"| M["mae.floravel.com.br\n(apps/mae PWA)"]
    L -->|"Login único + #auth=JWT"| P["psicologo.floravel.com.br\n(apps/psicologo)"]
    L -->|"Login único + #auth=JWT"| R["rh.floravel.com.br\n(apps/rh B2B)"]

    M & P & R & L -->|"/api-backend/*\n(Rewrite HTTPS Vercel)"| API["AWS EC2\n184.194.1.225:8080"]
```

1. **Monorepo com Workspaces (`npm workspaces`):** os 4 aplicativos (`landing`, `mae`, `psicologo`, `rh`) rodam em subdomínios independentes na Vercel, compartilhando utilitários e Design System via `@floravel/shared` (`packages/shared`).
2. **Autenticação Unificada Cross-Domain (`navigateToApp`):**
   * O login acontece de forma centralizada em `www.floravel.com.br/login`.
   * Conforme o `tipoPerfil` retornado pela API (`MAE`, `PSICOLOGO`, `RH`), [`packages/shared/src/appLinks.js`](./packages/shared/src/appLinks.js) redireciona para o portal correspondente transferindo a sessão via fragmento `#auth=...` (que não é enviado ao servidor e é limpo da URL imediatamente após hidratar o `localStorage`).
3. **Proxy Reverso HTTPS na Vercel (`/api-backend/*`):**
   * Cada portal possui seu `vercel.json` encaminhando `/api-backend/*` diretamente para a API Spring Boot na AWS EC2 (`http://184.194.1.225:8080/*`), eliminando erros de *Mixed Content* (HTTPS → HTTP) no navegador.
4. **Integração Ponta a Ponta & Resiliência:**
   * **Fluxo Corporativo (Mãe ↔ RH):** mães vinculadas ao Florável Corporate enviam cartas pela faixa *Seu espaço* (`CartaRhCard`), recebidas em tempo real na aba *Cartas das Mães* no Portal RH.
   * **Clube de Flores:** saldo e resgates sincronizados com `/api/maes/{id}/flores` no back-end, gerando vouchers únicos `FLR-XXXXXX`.

---

## 📁 Estrutura de Pastas do Monorepo

```text
Froravel-Front/
├── apps/
│   ├── landing/                     # @floravel/landing (:5173) — www.floravel.com.br
│   │   ├── public/                  # Imagens institucionais e assets estáticos
│   │   ├── src/
│   │   │   ├── Components/          # Header, Footer (PWA/Linktree/GitHub), Acessibilidade
│   │   │   └── Screen/
│   │   │       ├── Auth/            # LoginScreen, CadastroScreen, EmailConfirmationFlow, PasswordRecoveryFlow
│   │   │       ├── Landing/         # HomeScreen, Sobre, Explorar, Empresas, Profissionais, Impacto, Contato
│   │   │       └── NovaLanding/     # Variação editorial (/nova)
│   │   └── vercel.json              # Rewrite SPA + proxy /api-backend
│   │
│   ├── mae/                         # @floravel/mae (:5174) — mae.floravel.com.br (PWA)
│   │   └── src/
│   │       ├── Components/          # OnboardingQuizModal, InstallAppButton, DenunciaModal, MeetingRoomModal
│   │       └── Screen/
│   │           ├── Dashboard/       # DashboardScreen, HomeSeuEspaco, CartaRhCard, Diário, Cápsula, Humor
│   │           ├── Gamification/    # LojinhaFloresScreen (troca de flores integrada à API)
│   │           ├── Community/       # FeedScreen, ComunidadeScreen, BibliotecaScreen
│   │           └── Services/        # AgendamentoScreen, RedeApoioScreen, AjudaScreen
│   │
│   ├── psicologo/                   # @floravel/psicologo (:5175) — psicologo.floravel.com.br (PWA)
│   │   └── src/
│   │       ├── Components/          # DashboardLayout, Sidebar, LogoutModal, Acessibilidade Clínica
│   │       └── Screen/              # Painel, Agenda, MaesAtendidas, SalaAcolhimento, PerfilConfiguracoes
│   │
│   └── rh/                          # @floravel/rh (:5176) — rh.floravel.com.br (B2B ESG)
│       └── src/
│           ├── services/            # rhApi.js (licenças, K-Anonimato, cartas das mães)
│           ├── utils/               # rhSession.js, csvExport.js
│           └── screens/             # LicensesScreen, CartasMaesScreen, HealthReportsScreen, Billing, Settings
│
├── packages/
│   └── shared/                      # @floravel/shared
│       └── src/
│           ├── appLinks.js          # URLs oficiais (floravel.com.br), getApiBase(), navigateToApp()
│           └── styles/
│               └── floravel-ui.css  # Design System compartilhado (tokens, botões, alertas, fontes)
│
├── docs/equipe/                     # Fotos dos 8 integrantes da equipe
├── scripts/
│   └── atualizar-ip-backend.mjs     # Atualiza o IP da EC2 nos 4 vercel.json e em appLinks.js
├── .githooks/pre-commit             # Bloqueia commit acidental de chaves/segredos
├── iniciar-projeto.bat / .ps1       # Inicialização rápida local
└── package.json                     # Scripts globais do monorepo
```

---

## 🛠️ Stack Tecnológica

**Front-end & UI**  
<img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" /> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" /> <img src="https://img.shields.io/badge/JavaScript_ES2023-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router" /> <img src="https://img.shields.io/badge/PWA_(Workbox)-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />

**Qualidade, Testes & Padronização**  
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" /> <img src="https://img.shields.io/badge/Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white" alt="Testing Library" /> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint" />

**Cloud, Hospedagem & DNS**  
<img src="https://img.shields.io/badge/Vercel_Edge_(4_Projetos)-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" /> <img src="https://img.shields.io/badge/Registro.br_(DNS_%2B_SSL)-1F3A27?style=flat-square&logo=cloudflare&logoColor=white" alt="DNS" />

**Versionamento & Segurança**  
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Pre--Commit_Anti--Segredos-B91C1C?style=flat-square&logo=git&logoColor=white" alt="Pre-Commit" />

---

## 🚀 Como Rodar Localmente, Build & Testes

### Pré-requisitos
* **Node.js** `>= 20` e **npm** `>= 10`

### Instalação e Execução Local
```bash
# 1. Instalar dependências de todos os workspaces
npm install

# 2. Rodar cada portal em desenvolvimento (terminais separados)
npm run dev:landing     # http://localhost:5173
npm run dev:mae         # http://localhost:5174
npm run dev:psicologo   # http://localhost:5175
npm run dev:rh          # http://localhost:5176
```

### Build, Testes e Operação
```bash
# Build de produção dos 4 portais (ou individual: build:landing, build:mae, build:psicologo, build:rh)
npm run build:all

# Testes unitários (Vitest + Testing Library)
npm run test:all

# Lint em todos os workspaces
npm run lint:all

# Atualizar o IP público da EC2 nos 4 vercel.json e em packages/shared/src/appLinks.js
npm run ip:backend -- 184.194.1.225
```

---

## 👥 Equipe Florável

<table align="center">
  <tr>
    <td align="center" width="200">
      <img src="./docs/equipe/daniel.jpg" width="115" height="115" alt="Daniel Expedito" /><br />
      <strong>Daniel Expedito</strong><br />
      <sub>Desenvolvedor</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/luiz.jpg" width="115" height="115" alt="Luiz Gonzaga" /><br />
      <strong>Luiz Gonzaga</strong><br />
      <sub>Desenvolvedor / UX &amp; UI</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/maria.jpg" width="115" height="115" alt="Maria Rene" /><br />
      <strong>Maria Rene</strong><br />
      <sub>Desenvolvedora</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gabriela.jpg" width="115" height="115" alt="Gabriela Glicelio" /><br />
      <strong>Gabriela Glicelio</strong><br />
      <sub>Documentarista &amp; Financeiro</sub><br />
      <a href="#">LinkedIn</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="200">
      <img src="./docs/equipe/adrielly.jpg" width="115" height="115" alt="Adrielly Soares" /><br />
      <strong>Adrielly Soares</strong><br />
      <sub>Product Owner (P.O.)</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gustavo.jpg" width="115" height="115" alt="Gustavo Kazuhiro" /><br />
      <strong>Gustavo Kazuhiro</strong><br />
      <sub>Desenvolvedor</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/victor.png" width="115" height="115" alt="Victor" /><br />
      <strong>Victor</strong><br />
      <sub>Scrum Master</sub><br />
      <a href="#">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gabriel.jpg" width="115" height="115" alt="Gabriel" /><br />
      <strong>Gabriel</strong><br />
      <sub>Desenvolvedor</sub><br />
      <a href="#">LinkedIn</a>
    </td>
  </tr>
</table>

---

## 🙏 Agradecimentos

Mais do que um projeto de tecnologia, o **Florável** marcou um dos momentos mais especiais da nossa trajetória no **Instituto PROA**. Cada linha de código, cada tela desenhada e cada entrevista carrega histórias reais, superação e muita amizade.

### À Nossa Equipe & À Turma 5 (Equipe 5)
* **Aos 8 integrantes da Florável:** **Daniel Expedito**, **Luiz Gonzaga**, **Maria Rene**, **Gabriela Glicelio**, **Adrielly Soares**, **Gustavo Kazuhiro**, **Victor** e **Gabriel** — obrigado por nunca soltarem a mão um do outro nos momentos de pressão, por transformarem noites cansativas em aprendizado e por acreditarem desde o primeiro dia que podíamos criar algo com propósito real.
* **À Equipe 5 e às demais equipes da Turma 5 de Java:** nosso carinho e gratidão imensa a todos os colegas que dividiram essa caminhada com a gente. Obrigado por cada ensinamento compartilhado, pelas trocas entre equipes, pelas dicas nos momentos em que o código travava e, acima de tudo, por tornarem o nosso ambiente muito mais leve, acolhedor e divertido todos os dias.

### Aos Professores que Fizeram Parte dessa História
* **Gabriel Augusto** *(Professor da Turma 5 de Java)* — foi quem passou mais tempo ao nosso lado nessa jornada. Obrigado de coração por cada ensinamento, por cada dica que nos destravou e por dedicar tanto do seu tempo e paciência para nos ver crescer como profissionais e como pessoas.
* **Débora** — obrigado por acreditar no nosso projeto, por toda a ajuda na construção do **pitch** e por tornar possível as **aulas de AWS** para as turmas do PROA, que foram decisivas para colocarmos o Florável na nuvem.
* **Aurora** *(Professora de Comunicação)* — obrigado pelas aulas de português, pelo cuidado com os nossos currículos e por nos ensinar a comunicar nossa história e nosso pitch com confiança e verdade.
* **Cláudia** *(Professora de Projeto)* — obrigado pela forma humana e organizada como conduziu toda a sequência do projeto até o resultado final e a grande apresentação do **Demo Day**.

> *Levaremos o aprendizado, os laços construídos e o orgulho de ter vivido essa jornada no **Instituto PROA** para toda a vida.* 🌸💚

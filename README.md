# 🐍 Projeto UX/UI --- Portal do Aluno: Escola Sonserina de Magia

**Instituição:** Unifecaf\
**Disciplina:** UX & UI Design\
**Contratante:** Escola Sonserina de Magia\
**Ferramenta:** Figma\
**Autor(a):** \Lucas Eduardo Cunha\


------------------------------------------------------------------------

## 📌 Sumário

1.  [Visão Geral do Projeto](#1-visão-geral-do-projeto)
2.  [Problema e Usuário](#11-problema-e-usuário)
3.  [Jornada do Usuário](#12-jornada-do-usuário)
4.  [Estrutura da Solução (UX)](#13-estrutura-da-solução-ux)
5.  [Decisões de Interface (UI)](#14-decisões-de-interface-ui)
6.  [Acessibilidade e Inclusão](#15-acessibilidade-e-inclusão)
7.  [Protótipo Navegável](#16-protótipo-navegável)
8.  [Evidências e Prints](#evidências-e-prints)
9.  [Conclusão](#conclusão)
10. [Referências](#referências)

------------------------------------------------------------------------

## 1. Visão Geral do Projeto

O **Portal do Aluno da Escola Sonserina de Magia** é um produto digital
(web/app) que centraliza a vida acadêmica do aluno: matrícula, grade de
disciplinas, notas, biblioteca arcana, calendário de provas e
comunicação com professores.

O projeto foi contratado porque o sistema anterior apresentava:

-   ❌ Baixa adesão dos alunos;
-   ❌ Abandono nas primeiras interações;
-   ❌ Dificuldade de uso, com navegação confusa e visual datado.

**Missão:** redesenhar a experiência (UX) e a interface (UI) do portal,
tornando-o **claro, funcional, intuitivo e acessível**.

> 🖼️ **PRINT 01 --- Capa do projeto / Mockup principal**\
> ![Mockup principal](prints/01-capa.png)

------------------------------------------------------------------------

## 1.1 Problema e Usuário

### 🔎 Qual problema o produto resolve?

O portal resolve o **acesso fragmentado à informação acadêmica**. Antes,
o aluno precisava consultar e-mails, murais físicos e sistemas distintos
para visualizar notas, horários e materiais. O novo produto **unifica
tudo em uma única experiência**, reduzindo o esforço cognitivo e o
abandono nas primeiras interações.

### 👤 Quem é o usuário?

  -----------------------------------------------------------------------
  Persona                 Perfil                  Contexto de uso
  ----------------------- ----------------------- -----------------------
  **Aluno iniciante       Primeiro contato com a  Mobile, com apoio de
  (11--14 anos)**         escola, pouca autonomia responsável
                          digital                 

  **Aluno veterano        Usa o portal para a     Mobile e desktop
  (15--18 anos)**         rotina acadêmica        

  **Professor/Mestre**    Publica notas,          Desktop
                          materiais e avisos      
  -----------------------------------------------------------------------

**Persona principal --- "Aline, a Sonserina ambiciosa":**

-   16 anos, 5º ano da Sonserina;
-   Acessa o portal pelo celular entre as aulas;
-   Quer consultar **notas e prazos** rapidamente, sem cliques
    desnecessários.

> 🖼️ **PRINT 02 --- Persona / Mapa de empatia**\
> ![Persona Aline](prints/02-persona.png)

### 😖 Dores e necessidades

  -----------------------------------------------------------------------
  Dor                     Necessidade             Como o projeto responde
                          correspondente          
  ----------------------- ----------------------- -----------------------
  Não encontra as notas   Localização rápida e    Dashboard com "Notas"
                          óbvia                   em destaque

  Esquece prazos          Visibilidade de datas   Calendário e alertas na
                                                  home

  Navegação confusa       Menu simples e          Tab bar com 4 itens
                          previsível              fixos

  Textos pequenos / baixo Legibilidade            Tipografia ≥ 16px e
  contraste                                       contraste AA

  Falta de retorno do     Feedback claro          Confirmações e estados
  sistema                                         de erro
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 1.2 Jornada do Usuário

### 🧭 Fluxo principal

Onboarding → Login → Dashboard → **Notas** → Detalhe da disciplina →
**Calendário** → Detalhe do evento → **Biblioteca** → Material →
**Perfil** → Configurações de acessibilidade.

### 📊 Etapas e objetivos por interação

  ------------------------------------------------------------------------------
  \#             Etapa          Objetivo do    Ação no sistema    Emoção
                                usuário                           esperada
  -------------- -------------- -------------- ------------------ --------------
  1              Onboarding     Entender o     3 telas            Curiosidade
                                portal         explicativas +     
                                               "Começar"          

  2              Login          Entrar com     E-mail/senha ou    Confiança
                                segurança      login              
                                               institucional      

  3              Dashboard      Ver o que      Visão geral de     Controle
                                importa agora  notas, prazos e    
                                               avisos             

  4              Notas          Consultar      Lista de           Clareza
                                desempenho     disciplinas →      
                                               detalhe            

  5              Calendário     Não perder     Lista/calendário   Segurança
                                prazos         de eventos         

  6              Biblioteca     Acessar        Busca e filtros de Facilidade
                                material       materiais          

  7              Perfil         Ajustar        Alterar contraste, Inclusão
                                preferências   fonte e idioma     
  ------------------------------------------------------------------------------

> 🖼️ **PRINT 03 --- Mapa da jornada / User Flow no Figma**\
> ![Jornada do usuário](prints/03-jornada.png)

> 🖼️ **PRINT 04 --- Fluxo principal navegável (Figma, modo protótipo)**\
> ![User flow Figma](prints/04-user-flow.png)

### 📸 Prints da nova aplicação (por etapa do fluxo)

> 🖼️ **PRINT 05 --- Tela de Onboarding (3 frames)**\
> ![Onboarding](prints/05-onboarding.png)

> 🖼️ **PRINT 06 --- Tela de Login**\
> ![Login](prints/06-login.png)

> 🖼️ **PRINT 07 --- Dashboard**\
> ![Dashboard](prints/07-dashboard.png)

> 🖼️ **PRINT 08 --- Tela de Notas + Detalhe da disciplina**\
> ![Notas](prints/08-notas.png)

> 🖼️ **PRINT 09 --- Calendário / Prazos**\
> ![Calendário](prints/09-calendario.png)

> 🖼️ **PRINT 10 --- Biblioteca Arcana**\
> ![Biblioteca](prints/10-biblioteca.png)

> 🖼️ **PRINT 11 --- Perfil e Configurações de acessibilidade**\
> ![Perfil](prints/11-perfil.png)

------------------------------------------------------------------------

## 1.3 Estrutura da Solução (UX)

### 🗂️ Organização das telas

O produto foi estruturado em **4 áreas principais**, acessíveis por uma
Tab Bar fixa:

1.  **Início (Dashboard):** resumo do que importa;
2.  **Notas:** desempenho por disciplina;
3.  **Agenda:** calendário de provas e entregas;
4.  **Perfil:** dados e acessibilidade.

**Telas de apoio:** Onboarding, Login, Biblioteca (acessível pela home),
Detalhes e Configurações.

### 🔁 Lógica de navegação

-   **Navegação por abas** (mobile) e **sidebar** (desktop), seguindo um
    padrão mental conhecido;
-   **Hierarquia rasa:** no máximo 2 toques até qualquer informação
    crítica;
-   **Botão "voltar"** sempre visível em telas de detalhe;
-   **Busca global** no topo para acesso direto.

### ✅ Decisões para facilitar o uso

  -----------------------------------------------------------------------
  Decisão                             Justificativa
  ----------------------------------- -----------------------------------
  Destacar "Notas" e "Prazos" na home São as tarefas mais frequentes
                                      (dados da pesquisa)

  Usar rótulos curtos + ícones        Reconhecimento rápido e menor carga
                                      cognitiva

  Feedback imediato                   O sistema comunica o que aconteceu
  (toast/confirmação)                 

  Estados vazios e de erro ilustrados Evita "tela em branco" e abandono

  Consistência de componentes         Reduz aprendizado e erro
  -----------------------------------------------------------------------

> 🖼️ **PRINT 12 --- Arquitetura da informação / Sitemap**\
> ![Sitemap](prints/12-sitemap.png)

> 🖼️ **PRINT 13 --- Wireframes (baixa fidelidade)**\
> ![Wireframes](prints/13-wireframes.png)

------------------------------------------------------------------------

## 1.4 Decisões de Interface (UI)

### 🎨 Paleta de cores (identidade Sonserina)

  Uso            Cor               Hex
  -------------- ----------------- -----------
  Primária       Verde Sonserina   `#1B4332`
  Secundária     Verde médio       `#2D6A4F`
  Destaque/CTA   Prata claro       `#D8E2DC`
  Alerta         Âmbar             `#E9C46A`
  Erro           Vermelho          `#C1121F`
  Texto          Grafite           `#1F2933`
  Fundo          Branco            `#FFFFFF`

**Justificativa:** verde e prata remetem à identidade da Sonserina
(ambição e tradição), mantendo **contraste AA** entre texto e fundo para
favorecer a legibilidade.

### 🔤 Tipografia

-   **Títulos:** *Cinzel* (serifada, remete à tradição mágica), com uso
    moderado;
-   **Corpo/UI:** *Inter* (sans-serif, com alta legibilidade em telas);
-   **Escala:** 12 / 14 / 16 / 20 / 24 / 32 px;
-   **Tamanho mínimo do corpo:** **16px**.

### 🧩 Componentes

-   Botões primário, secundário e terciário com estados (hover, focus e
    disabled);
-   Cards de disciplina com barra de progresso;
-   Tabs, modais, toasts e inputs com rótulo flutuante;
-   **Design tokens** no Figma (cores, espaçamento e tipografia) para
    garantir consistência.

> 🖼️ **PRINT 14 --- Style Guide / Design Tokens no Figma**\
> ![Style guide](prints/14-style-guide.png)

> 🖼️ **PRINT 15 --- Biblioteca de componentes / Variantes**\
> ![Componentes](prints/15-componentes.png)

> 🖼️ **PRINT 16 --- Comparativo ANTES x DEPOIS da interface**\
> ![Antes e depois](prints/16-antes-depois.png)

------------------------------------------------------------------------

## 1.5 Acessibilidade e Inclusão

### ♿ Acessibilidade

-   **Contraste** de acordo com WCAG 2.1 nível AA (verificado no plugin
    Stark/Contrast);
-   **Navegação por teclado** e foco visível em todos os elementos
    interativos;
-   **Textos alternativos** em ícones e imagens;
-   **Tamanho mínimo de toque:** 44 × 44px;
-   **Modo alto contraste** e **ajuste de fonte** nas configurações do
    perfil.

### 👁️ Clareza visual

-   Hierarquia tipográfica clara e uso de **espaço em branco**;
-   Ícones acompanhados de rótulos (nunca ícone isolado em ações
    críticas);
-   Mensagens de erro objetivas e com sugestão de correção.

### 🌍 Diversidade de usuários

-   Linguagem **simples e acolhedora**, sem jargões;
-   **Modo escuro** para diferentes contextos de uso;
-   Suporte a **leitor de tela** (ordem de leitura correta no Figma);
-   Design **responsivo** (mobile-first → desktop).

> 🖼️ **PRINT 17 --- Configurações de acessibilidade (alto contraste,
> fonte)**\
> ![Acessibilidade](prints/17-acessibilidade.png)

> 🖼️ **PRINT 18 --- Teste de contraste (plugin Stark/Contrast)**\
> ![Contraste](prints/18-contraste.png)

> 🖼️ **PRINT 19 --- Versão responsiva desktop**\
> ![Desktop](prints/19-desktop.png)

------------------------------------------------------------------------

## 1.6 Protótipo Navegável

🔗 **Link do protótipo no Figma:** \[COLE AQUI O LINK DO SEU PROTÓTIPO\]

> 🖼️ **PRINT 20 --- Configuração do protótipo no Figma (conexões)**\
> ![Protótipo](prints/20-prototipo.png)

> 🖼️ **PRINT 21 --- QR Code / Link do protótipo**\
> ![QR Code](prints/21-qrcode.png)

------------------------------------------------------------------------

## 📁 Evidências e Prints

Todos os prints devem ser salvos na pasta `/prints` do repositório, com
os nomes indicados abaixo (`01-capa.png` a `21-qrcode.png`).

  \#   Evidência                   Arquivo                   Status
  ---- --------------------------- ------------------------- --------
  01   Capa / mockup principal     `01-capa.png`             ☐
  02   Persona / mapa de empatia   `02-persona.png`          ☐
  03   Jornada do usuário          `03-jornada.png`          ☐
  04   User flow no Figma          `04-user-flow.png`        ☐
  05   Onboarding                  `05-onboarding.png`       ☐
  06   Login                       `06-login.png`            ☐
  07   Dashboard                   `07-dashboard.png`        ☐
  08   Notas + detalhe             `08-notas.png`            ☐
  09   Calendário                  `09-calendario.png`       ☐
  10   Biblioteca                  `10-biblioteca.png`       ☐
  11   Perfil / acessibilidade     `11-perfil.png`           ☐
  12   Sitemap                     `12-sitemap.png`          ☐
  13   Wireframes                  `13-wireframes.png`       ☐
  14   Style guide                 `14-style-guide.png`      ☐
  15   Componentes                 `15-componentes.png`      ☐
  16   Antes x Depois              `16-antes-depois.png`     ☐
  17   Config. acessibilidade      `17-acessibilidade.png`   ☐
  18   Teste de contraste          `18-contraste.png`        ☐
  19   Versão desktop              `19-desktop.png`          ☐
  20   Config. do protótipo        `20-prototipo.png`        ☐
  21   QR Code / link              `21-qrcode.png`           ☐

------------------------------------------------------------------------

## ✅ Conclusão

O projeto do **Portal do Aluno da Escola Sonserina de Magia** demonstra
a aplicação prática de fundamentos de **UX** (pesquisa, jornada e
arquitetura da informação) e **UI** (sistema visual, componentes e
design tokens), resultando em uma interface **clara, funcional,
intuitiva e acessível**.

As decisões foram guiadas pelas dores reais dos usuários, com foco na
redução do abandono e no aumento da adesão ao produto.

------------------------------------------------------------------------

## 📚 Referências

-   NIELSEN, Jakob. *10 Heurísticas de Usabilidade para Design de
    Interface de Usuário*.
-   W3C. *Web Content Accessibility Guidelines (WCAG) 2.1*.
-   Figma. *Documentação oficial de prototipagem e componentes*.
-   Design System: Material Design 3 / Apple Human Interface Guidelines.

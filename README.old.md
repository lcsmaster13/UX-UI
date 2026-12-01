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

O **Portal do Professor/aluno da Escola Sonserina de Magia** é um produto digital
(web/app) que centraliza a vida acadêmica do Professor: Aulas, grade de
disciplinas, notas, biblioteca arcana, calendário de provas e
comunicação com Alunos.

O projeto foi contratado porque o sistema anterior apresentava:

-   ❌ Baixa adesão dos Professores;
-   ❌ Abandono nas primeiras interações;
-   ❌ Dificuldade de uso, com navegação confusa e visual datado.

**Missão:** redesenhar a experiência (UX) e a interface (UI) da area de login,
tornando-o **claro, funcional, intuitivo e acessível**.

> 🖼️ **PRINT 01 --- Capa do projeto / Mockup principal**\
> ![Mockup principal](prints/01-capa.png)

------------------------------------------------------------------------

## 1.1 Problema e Usuário

### 🔎 Qual problema o produto resolve?

O portal resolve o **acesso fragmentado à informação acadêmica**. Antes,
o Professor precisava consultar e-mails, murais físicos e sistemas distintos
para visualizar notas, horários e materiais. O novo produto **unifica
tudo em uma única experiência**, reduzindo o esforço cognitivo e o
abandono nas primeiras interações.

### 👤 Quem é o usuário?

  -----------------------------------------------------------------------
  Persona                 Perfil                  Contexto de uso
  ----------------------- ----------------------- -----------------------
  **Alunos matriculados   Primeiro contato com a  Mobile, com apoio de
  (12--16 anos)**         escola, pouca autonomia responsável
                          digital                 

  **adm escolar           Usa o portal para a     Mobile e desktop
  (30--45 anos)**         rotina acadêmica        

  **Professor/Mestre**    Publica notas,          Desktop
                          materiais e avisos      
  -----------------------------------------------------------------------

**Persona principal --- "Aline, a Sonserina ambiciosa":**

-   16 anos, 5º ano da Sonserina;
-   Acessa o portal pelo celular entre as aulas;
-   Quer consultar **notas e prazos** rapidamente, sem cliques
    desnecessários.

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

> 🖼️ **PRINT 03 --- Mapa da jornada**\
> ![Jornada do usuário](prints/01-capa.png)

> 🖼️ **PRINT 04 --- Fluxo principal navegável**\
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


------------------------------------------------------------------------


### 👁️ Clareza visual

-   Hierarquia tipográfica clara e uso de **espaço em branco**;
-   Ícones acompanhados de rótulos (nunca ícone isolado em ações
    críticas);
-   Mensagens de erro objetivas e com sugestão de correção.



------------------------------------------------------------------------

## 1.6 Protótipo Navegável

🔗 **Link do protótipo no Figma:** \[[acessar prototipo ](https://www.figma.com/proto/3mNQlDODsqmPzpgwbFQzp7/School-Staff-Application-Ui-Community?node-id=0-1&p=f&t=WApz6qvlJfn2mM2y-0&scaling=scale-down&content-scaling=fixed&starting-point-node-id=3%3A4&show-proto-sidebar=1)\]



------------------------------------------------------------------------


------------------------------------------------------------------------

## ✅ Conclusão

O projeto do **Portal  da Escola Sonserina de Magia** demonstra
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

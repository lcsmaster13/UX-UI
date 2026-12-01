# 🐍 Projeto UX/UI --- Portal do Professor: Escola Sonserina de Magia

**Instituição:** Unifecaf\
**Disciplina:** UX & UI Design\
**Contratante:** Escola Sonserina de Magia\
**Ferramenta:** Figma\
**Autor(a):** \[Lucas Eduardo Cunha\]\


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

O **Portal do Professor da Escola Sonserina de Magia** é um produto
digital (web/app) que centraliza a vida acadêmica do aluno: matrícula,
grade de disciplinas, notas, biblioteca arcana, calendário de provas e
comunicação com professores.

O projeto foi contratado porque o sistema anterior apresentava:

-   ❌ Baixa adesão;
-   ❌ Abandono nas primeiras interações;
-   ❌ Dificuldade de uso, com navegação confusa e visual datado.

**Missão:** redesenhar a experiência (UX) e a interface (UI),
priorizando a facilidade de acesso e oferecendo ferramentas claras e
intuitivas para a gestão da rotina acadêmica do professor.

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

**Persona principal --- "Silvana, a Sonserina ambiciosa":**

-   36 anos, Professora da Sonserina;
-   Acessa o portal pelo celular entre as aulas;
-   Quer marcar  **notas e prazos** rapidamente, sem cliques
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

**Login → Dashboard → Calendário → Seleção da turma → Lista de alunos →
Controle de presença → Notas → Perfil/Configurações.**

O fluxo prioriza o acesso às funcionalidades mais importantes da rotina
do professor, evitando caminhos desnecessários e facilitando a
localização das informações.

### 📊 Etapas e objetivos por interação

  ---------------------------------------------------------------------------
  \#             Etapa          Objetivo do    Ação no sistema Resultado
                                professor                      esperado
  -------------- -------------- -------------- --------------- --------------
  1              Login          Acessar o      Informar        Acesso simples
                                portal sem     credenciais e   e confiança
                                dificuldades   entrar          

  2              Dashboard      Visualizar     Consultar       Organização
                                informações    resumo da       
                                importantes    rotina          
                                               acadêmica       

  3              Calendário     Conferir       Visualizar      Planejamento
                                aulas, provas  datas e eventos 
                                e compromissos                 

  4              Turmas         Localizar uma  Selecionar a    Acesso rápido
                                turma          turma desejada  

  5              Presenças      Registrar      Marcar presença Agilidade
                                participação   na lista da     
                                dos alunos     turma           

  6              Notas          Registrar ou   Acessar alunos  Clareza
                                consultar      e informações   
                                desempenho     de notas        

  7              Perfil         Consultar ou   Acessar         Facilidade
                                ajustar        configurações   
                                preferências   disponíveis     
  ---------------------------------------------------------------------------

> 🖼️ **PRINT 03 --- Jornada do professor / Mapa de experiência**\
> ![Jornada do usuário](prints/03-jornada.png)

> 🖼️ **PRINT 04 --- Fluxo principal navegável no Figma**\
> ![User flow Figma](prints/04-user-flow.png)

### 📸 Prints da aplicação por etapa do fluxo

> 🖼️ **PRINT 05 --- Tela de Login redesenhada**\
> ![Login](prints/05-login.png)

> 🖼️ **PRINT 06 --- Dashboard do professor**\
> ![Dashboard](prints/06-dashboard.png)

> 🖼️ **PRINT 07 --- Calendário acadêmico**\
> ![Calendário](prints/07-calendario.png)

> 🖼️ **PRINT 08 --- Seleção e visualização de turmas**\
> ![Turmas](prints/08-turmas.png)

> 🖼️ **PRINT 09 --- Lista de alunos e controle de presença**\
> ![Presenças](prints/08-turmas.png)

> 🖼️ **PRINT 10 --- Lançamento e consulta de notas**\
> ![Notas](prints/10-notas.png)


------------------------------------------------------------------------

## 1.3 Estrutura da Solução (UX)

### 🗂️ Organização das telas

A solução foi organizada em áreas funcionais que atendem às principais
atividades do professor:

1.  **Dashboard:** visão geral da rotina e acesso rápido às
    funcionalidades;
2.  **Calendário:** organização de aulas, avaliações e compromissos;
3.  **Turmas e Presenças:** acesso às listas de alunos e registro de
    frequência;
4.  **Notas:** lançamento e consulta de notas dos alunos;
5.  **Perfil/Configurações:** informações e preferências do usuário.

**Tela de entrada:** Login, redesenhado para reduzir as dificuldades de
acesso identificadas no sistema anterior.

### 🔁 Lógica de navegação

-   **Acesso simplificado:** formulário de login com hierarquia visual
    clara;
-   **Navegação objetiva:** funcionalidades agrupadas de acordo com as
    tarefas do professor;
-   **Hierarquia rasa:** reduzir a quantidade de etapas necessárias para
    chegar às funções mais utilizadas;
-   **Contexto preservado:** facilitar o entendimento de qual turma ou
    área está sendo acessada;
-   **Ações claras:** botões e rótulos que indiquem objetivamente o que
    acontece ao serem acionados;
-   **Retorno do sistema:** apresentar confirmações e mensagens de erro
    compreensíveis.

### ✅ Decisões para facilitar o uso

  -----------------------------------------------------------------------
  Decisão                             Justificativa
  ----------------------------------- -----------------------------------
  Priorizar o redesenho do login      A tela de acesso era a principal
                                      dor identificada e estava associada
                                      ao abandono

  Criar um dashboard objetivo         Facilitar a visualização da rotina
                                      e o acesso às funções principais

  Centralizar o calendário            Ajudar o professor a organizar
                                      aulas, provas e compromissos

  Organizar alunos por turma          Tornar a localização dos estudantes
                                      mais simples

  Facilitar o controle de presença    Reduzir o esforço para registrar a
                                      frequência

  Organizar o lançamento de notas     Facilitar o acompanhamento do
                                      desempenho dos alunos

  Manter padrões visuais e de         Reduzir a necessidade de reaprender
  navegação                           o uso em cada tela

  Oferecer feedback das ações         Dar segurança ao professor durante
                                      o uso
  -----------------------------------------------------------------------


------------------------------------------------------------------------

## 1.4 Decisões de Interface (UI)



### 🔤 Tipografia

-   **Títulos:** *Cinzel* --- fonte serifada que remete à tradição
    mágica, utilizada com moderação;
-   **Corpo/UI:** *Inter* --- fonte sans-serif com boa legibilidade em
    interfaces digitais;
-   **Escala tipográfica:** 12 / 14 / 16 / 20 / 24 / 32 px;
-   **Texto de leitura:** priorizar tamanho mínimo de 16px sempre que
    aplicável.

### 🧩 Componentes

-   Campos de login com rótulos claros e estados visuais;
-   Botões primários e secundários com estados de interação;
-   Cards de resumo no dashboard;
-   Componentes de calendário e identificação de eventos;
-   Listas de turmas e alunos;
-   Controles visuais para registro de presença;
-   Campos e elementos para lançamento e consulta de notas;
-   Menus, modais, mensagens de confirmação e alertas;
-   **Design tokens** no Figma para padronizar cores, espaçamentos e
    tipografia.



------------------------------------------------------------------------

## 1.5 Acessibilidade e Inclusão

### ♿ Acessibilidade

-   Contraste adequado entre texto e fundo, tendo como referência as
    diretrizes WCAG 2.1 nível AA;
-   Campos de formulário com rótulos objetivos;
-   Foco visual perceptível nos elementos interativos;
-   Navegação por teclado, quando suportada pela implementação;
-   Textos alternativos para imagens e ícones informativos;
-   Áreas de toque e clique com dimensões confortáveis;
-   Mensagens de erro que expliquem o problema e orientem a correção.

### 👁️ Clareza visual

-   Hierarquia tipográfica consistente;
-   Uso adequado de espaços e agrupamento de informações;
-   Ícones acompanhados de rótulos nas ações importantes;
-   Identificação clara de turmas, datas e informações dos alunos;
-   Feedback visual após ações como salvar, registrar presença ou lançar
    notas.

### 🌍 Experiência inclusiva

-   Linguagem simples e direta, evitando termos desnecessariamente
    técnicos;
-   Interface responsiva, considerando diferentes tamanhos de tela;
-   Organização visual que facilite a leitura de listas e informações
    acadêmicas;
-   Estados de erro, sucesso e carregamento compreensíveis.


------------------------------------------------------------------------

## 1.6 Protótipo Navegável

🔗 **Link do protótipo no Figma:** \[[LINK PARA ACESSAR PROTÓTIPO](https://www.figma.com/proto/3mNQlDODsqmPzpgwbFQzp7/School-Staff-Application-Ui--Community-?node-id=5-54&t=WApz6qvlJfn2mM2y-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=3%3A4)\]

O protótipo deve demonstrar o fluxo de utilização do professor, com
atenção especial ao acesso inicial e às principais tarefas acadêmicas:

-   Login e entrada no portal;
-   Visualização do dashboard;
-   Consulta ao calendário;
-   Acesso às turmas e listas de alunos;
-   Registro de presença;
-   Lançamento e consulta de notas.

> 🖼️ **PRINT 20 --- Configuração do protótipo no Figma (conexões)**\
> ![Protótipo](prints/20-prototipo.png)


------------------------------------------------------------------------

## 📁 Evidências e Prints

Salvar as evidências na pasta `/prints` do repositório. Os nomes abaixo
representam a organização sugerida para os arquivos; ajuste-os caso as
telas finais do protótipo tenham outra nomenclatura.



------------------------------------------------------------------------

## ✅ Conclusão

O projeto do **Portal do Professor da Escola Sonserina de Magia**
demonstra a aplicação prática dos fundamentos de UX e UI Design na
melhoria de uma plataforma voltada à rotina acadêmica dos professores.

A principal dor identificada no sistema anterior estava na página de
login, cuja baixa usabilidade dificultava o acesso e contribuía para o
abandono nas primeiras interações. Por isso, o redesenho prioriza uma
experiência de entrada mais simples, clara e intuitiva.

Além da melhoria no acesso, a proposta centraliza funcionalidades
importantes para o trabalho docente, como calendário acadêmico, controle
de presença e lançamento e consulta de notas dos alunos.

Dessa forma, o projeto busca reduzir dificuldades de navegação,
facilitar tarefas recorrentes e oferecer uma experiência digital mais
organizada, funcional e acessível, colocando as necessidades do
professor no centro das decisões de design.

------------------------------------------------------------------------

## 📚 Referências

-   NIELSEN, Jakob. *10 Heurísticas de Usabilidade para Design de
    Interface de Usuário*.
-   W3C. *Web Content Accessibility Guidelines (WCAG) 2.1*.
-   Figma. *Documentação oficial de prototipagem e componentes*.
-   Design System: Material Design 3 / Apple Human Interface Guidelines.

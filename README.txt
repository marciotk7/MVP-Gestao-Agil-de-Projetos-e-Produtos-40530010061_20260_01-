================================================================================
MINDFLOW
Plataforma de Bem-Estar Mental para Trabalhadores Remotos
================================================================================

Trabalho de MVP — Disciplina: Gestão Ágil de Projetos e Produtos
Pós-Graduação em Engenharia de Software


================================================================================
SOBRE O PRODUTO
================================================================================

O MindFlow é uma plataforma SaaS de saúde mental voltada para trabalhadores
remotos. O produto oferece check-in emocional diário, meditações guiadas,
acompanhamento de humor e conexão com psicólogos online.

Problema: Trabalhadores remotos enfrentam isolamento, burnout e ansiedade
de forma crescente, sem acesso fácil a ferramentas de autogestão emocional
ou suporte profissional acessível.

Solução: Uma plataforma mobile que transforma o monitoramento emocional em
hábito diário e conecta o usuário a psicólogos parceiros sem burocracia.


================================================================================
EQUIPE (SCRUM TEAM)
================================================================================

Papel               Nome              Habilidades principais
------------------  ----------------  -----------------------------------------
Product Owner       —                 Visão de produto, backlog, stakeholders
Scrum Master        —                 Facilitação, impedimentos, métricas
Dev Frontend        Ana Lima          React Native, UX, design system, APIs REST
Dev Backend         Carlos Souza      Node.js, PostgreSQL, OAuth2, LGPD, FCM
Designer UX/UI      Mariana Costa     Pesquisa, wireframes, Figma, usabilidade

Sprints de 2 semanas | Velocidade: 30 Story Points por sprint


================================================================================
STAKEHOLDERS
================================================================================

Stakeholder              Tipo                  Interesse principal
-----------------------  --------------------  --------------------------------
Trabalhadores Remotos    Usuário / Cliente B2C  Equilíbrio emocional e autocuidado
RH de Empresas Tech      Cliente B2B            Benefício de saúde mental para times
Psicólogos Parceiros     Parceiro / Usuário     Ampliar carteira, agenda digital
Investidores / CEO       Patrocinador           MAU, retenção, crescimento de receita
Time de Desenvolvimento  Interno                Clareza de requisitos, boas práticas


================================================================================
ESTRUTURA DO REPOSITÓRIO
================================================================================

/
├── canvas-url.txt                  URL do board Miro com a Lean Inception
│
├── lean-inception.pdf              Todas as 9 etapas da Lean Inception
│                                   (Visão, É/Não É, Objetivos, Personas,
│                                    Jornadas, Brainstorm, Revisão, Sequenciador,
│                                    MVP Canvas)
│
├── product-backlog.pdf             Backlog do produto completo
│                                   (Épicos EP-01 a EP-09, Features FT-01 a FT-10,
│                                    Histórias US-001 a US-011, DoR e DoD)
│
├── product-backlog-jira.txt        Backlog em formato texto para importação
│                                   via Rovo (IA do Jira)
│
├── sprint-backlog.pdf              Backlog da Sprint 1 detalhado
│                                   (7 histórias + 2 enablers = 30 SP)
│
├── sprint-backlog-jira.txt         Sprint backlog em formato texto para
│                                   importação via Rovo (IA do Jira)
│
└── wireframes/
    ├── wireframe-01-splash.svg            Tela 1 — Splash e Entrada
    ├── wireframe-02-cadastro.svg          Tela 2 — Cadastro (US-001)
    ├── wireframe-03-checkin.svg           Tela 3 — Check-in Emocional (US-004)
    ├── wireframe-04-dashboard.svg         Tela 4 — Dashboard Semanal (US-006)
    ├── wireframe-05-calendario.svg        Tela 5 — Calendário de Humor (US-007)
    └── wireframe-06-perfil.svg            Tela 6 — Perfil do Usuário (US-003)


================================================================================
LEAN INCEPTION — RESUMO DAS ETAPAS
================================================================================

Etapa 1  Visão do Produto
         Para trabalhadores remotos que sofrem com isolamento e sobrecarga
         mental, o MindFlow é uma plataforma digital de saúde mental que
         oferece check-in emocional diário, meditações guiadas e acesso a
         psicólogos — ao contrário de apps genéricos, nosso produto é
         desenvolvido com foco exclusivo no trabalhador remoto.

Etapa 2  É / Não É / Faz / Não Faz
         É: plataforma de autoconhecimento e bem-estar, app mobile SaaS,
         canal de conexão com psicólogos credenciados.
         Não é: substituto de terapia clínica, sistema de diagnóstico,
         rede social ou sistema de emergência psiquiátrica.

Etapa 3  Objetivos por Stakeholder
         5 stakeholders mapeados com 4 a 5 objetivos cada, agrupados em
         3 clusters: Autocuidado, Acesso a Profissionais, Métricas e Negócio.

Etapa 4  Personas
         Ana (32 anos, Dev Frontend remota): burnout, linha trabalho/vida
         borrada, busca autogestão emocional e psicólogo sem burocracia.
         Rafael (41 anos, Tech Lead remoto): sensação de isolamento,
         dificuldade de liderar times à distância, aberto a terapia online.

Etapa 5  Jornada do Usuário
         Ana (B2C): Descoberta → Cadastro → Primeiro check-in → Meditação
         → Engajamento → Dashboard → Sessão com psicólogo.
         Rafael (B2B): Convite do RH → Cadastro SSO → Check-in → Meditação
         contextual → Sessões quinzenais regulares.

Etapa 6  Brainstorm de Funcionalidades
         60+ funcionalidades geradas em 6 módulos: Humor, Meditação,
         Psicólogos, Perfil, Corporativo (B2B) e Engajamento/Social.

Etapa 7  Revisão Técnica, de Negócio e de UX
         18 funcionalidades avaliadas por esforço (E), valor de negócio (N)
         e impacto em UX. 8 priorizadas para o MVP.

Etapa 8  Sequenciador
         15 ondas distribuídas em MVP (ondas 1–7), Incremento 1 (8–11)
         e Incremento 2 (12–15), seguindo as regras de Caroli.

Etapa 9  MVP Canvas
         Proposta de valor, segmentos, jornadas, funcionalidades do MVP,
         resultado esperado, métricas de sucesso e cronograma consolidados.


================================================================================
BACKLOG DO PRODUTO — ÉPICOS DO MVP
================================================================================

ID      Épico                                 Prioridade  Status
------  ------------------------------------  ----------  --------------------
EP-01   Autenticação e Gestão de Perfil       Alta        MVP
EP-02   Check-in Emocional Diário             Alta        MVP
EP-03   Dashboard de Progresso e Humor        Alta        MVP
EP-04   Biblioteca de Meditações              Alta        MVP
EP-05   Agendamento com Psicólogo             Alta        MVP
EP-06   Comunidade e Grupos de Apoio          Média       Incremento 2
EP-07   Gamificação e Conquistas              Média       Incremento 1
EP-08   Integração Corporativa B2B            Alta        Incremento 1
EP-09   Relatórios e Exportação               Baixa       Incremento 1


================================================================================
SPRINT 1 — RESUMO
================================================================================

Sprint Goal:
Ao final desta sprint, o usuário consegue criar uma conta, fazer login,
registrar seu humor diário e visualizar o histórico semanal no dashboard —
estabelecendo o núcleo funcional e o loop de engajamento do MindFlow.

Período: 2 semanas | Capacidade: 30 Story Points

ID       Título                                    SP   Responsável
-------  ----------------------------------------  ---  ----------------------
US-001   Cadastro com email e senha                 3   Carlos + Ana
US-002   Login com Google OAuth                     2   Carlos + Ana
US-003   Edição de perfil e objetivo pessoal        2   Ana + Carlos
US-004   Registro de humor diário (escala 1–5)      5   Ana + Carlos
US-005   Notificação push diária de lembrete        3   Carlos
US-006   Gráfico semanal de humor                   5   Ana
US-007   Calendário mensal de humor                 3   Ana
EN-001   Infraestrutura e CI/CD                     5   Carlos
EN-002   Design System base no Figma                2   Mariana
-------  ----------------------------------------  ---  ----------------------
TOTAL                                              30 SP


================================================================================
DEFINITION OF READY (DoR)
================================================================================

Uma história está pronta para a sprint quando:

1. Escrita no formato: Como [perfil], quero [ação] para [benefício]
2. Critérios de aceitação definidos e validados pelo PO (mínimo 3)
3. Estimativa em story points realizada pelo time
4. Independente ou com dependências identificadas e resolvidas
5. Dentro da capacidade de uma sprint (máx. 8 SP)
6. Wireframes disponíveis quando aplicável
7. Requisitos técnicos e de integração identificados
8. Sem dúvidas bloqueantes para o desenvolvimento


================================================================================
DEFINITION OF DONE (DoD)
================================================================================

Uma história está concluída quando:

FUNCIONAL
1. Todos os critérios de aceitação atendidos e validados pelo PO
2. Testado manualmente pelo desenvolvedor

QUALIDADE
3. Cobertura de testes unitários maior ou igual a 70% para código novo
4. Testes de integração executados sem falhas críticas
5. Code review aprovado por pelo menos um par
6. Sem débito técnico crítico; linting e formatação aplicados

REQUISITOS NÃO FUNCIONAIS
7. APIs respondem em 2 segundos ou menos — p95  [RNF - Performance]
8. Telas carregam em 3 segundos ou menos em 4G  [RNF - Performance]
9. Dados sensíveis criptografados em trânsito (TLS 1.2+) e em repouso
                                                 [RNF - Segurança]
10. Dados pessoais tratados conforme LGPD        [RNF - Conformidade]
11. Componentes seguem WCAG 2.1 AA              [RNF - Acessibilidade]

ENTREGA
12. Feature integrada na branch principal e deployada em homologação
13. PO validou a entrega em homologação antes do aceite final


================================================================================
WIREFRAMES — TELAS DA SPRINT 1
================================================================================

Tela 1  wireframe-01-splash.svg
        Splash de entrada com proposta de valor e CTAs de cadastro e login.

Tela 2  wireframe-02-cadastro.svg
        Formulário de cadastro com validação em tempo real, indicador de
        força de senha e opção de login via Google OAuth. (US-001)

Tela 3  wireframe-03-checkin.svg
        Tela principal de check-in emocional com escala de 5 emojis,
        campo de nota livre e badge de sequência de dias. (US-004)

Tela 4  wireframe-04-dashboard.svg
        Dashboard semanal com gráfico de linha de humor, linha de média,
        pontos interativos e card de insight automático. (US-006)

Tela 5  wireframe-05-calendario.svg
        Calendário mensal com dias coloridos por nível de humor, navegação
        entre meses e modal de detalhe do dia selecionado. (US-007)

Tela 6  wireframe-06-perfil.svg
        Tela de perfil com upload de foto, campo de objetivo pessoal e
        configuração de horário de notificação push. (US-003)

Formato: SVG — importável diretamente no Figma via File > Place Image
         ou arrastando o arquivo para o canvas do Figma.


================================================================================
STACK TECNOLÓGICO (REFERÊNCIA)
================================================================================

Camada          Tecnologia
--------------  ---------------------------------------------------------------
Mobile          React Native com Expo (iOS e Android)
Backend         Node.js com Express
Banco de dados  PostgreSQL (Railway ou AWS RDS)
Autenticação    JWT + Google OAuth 2.0 (passport-google-oauth20)
Notificações    Firebase Cloud Messaging (FCM)
Storage         AWS S3 (fotos de perfil e áudios de meditação)
CI/CD           GitHub Actions
Ambiente        Railway (dev e staging) / AWS (produção)
Segurança       TLS 1.2+, bcrypt (custo 12), criptografia em repouso, LGPD


================================================================================
MÉTRICAS DE SUCESSO DO MVP
================================================================================

Ativação
  200 usuários cadastrados nos primeiros 60 dias após lançamento
  80% dos usuários completa o onboarding e faz o primeiro check-in

Engajamento
  70% de retenção em 30 dias (D30 retention)
  Média de 5 ou mais check-ins por usuário ativo por semana
  40% dos usuários usa meditação pelo menos 1 vez por semana

Satisfação e Receita
  NPS maior ou igual a 40 (medido no D30 de cada coorte)
  50 ou mais sessões com psicólogos agendadas no segundo mês
  Taxa de conversão freemium para pago maior ou igual a 10% em 90 dias


================================================================================
FERRAMENTAS UTILIZADAS
================================================================================

Ferramenta      Finalidade
--------------  ---------------------------------------------------------------
Miro            Lean Inception e MVP Canvas (ver canvas-url.txt)
Jira + Rovo     Criação e gestão do product backlog e sprint backlog
Figma           Prototipação de baixa fidelidade (wireframes SVG importados)


================================================================================
FIM DO README
================================================================================

## Atalhos
* [1ª Iteração](https://github.com/ES2-UFPI/MeuPlebiscito/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#1%C2%BA-itera%C3%A7%C3%A3o)
* [2ª Iteração](https://github.com/ES2-UFPI/MeuPlebiscito/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#2%C2%BA-itera%C3%A7%C3%A3o)
* 3ª Iteração
## Histórico de revisões deste documento<html><body>
<!--StartFragment-->
Data | Versão | Descrição | Ator
-- | -- | -- | --
10/05/2025 | 0.1 | Sprint 1: Planejamento | Heverton Macedo
27/05/2025| 0.2| Srpint 1: Review| Heverton Macedo
-- | -- | -- | --
-- | -- | -- | --
-- | ... |   |  
<!--EndFragment-->
# 1º Iteração
## Informações do Sprint<html><body>
<!--StartFragment-->
Descrição | Valor
-- | --
Data de Início | 13/05/2025
Data de Término | 27/05/2025
Total de Pontos | 24
Duração | 14 dias
Líder | Heverton Macedo

<!--EndFragment-->
## História Planejada do Sprint<html><body>
<!--StartFragment-->
Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada
-- | -- | -- | -- | -- | --
Definição das Fontes de Dados | Pesquisar e selecionar APIs oficiais para extrair dados| [#1](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355789&issue=ES2-UFPI%7CMeuPlebiscito%7C1) | 2 | Kauã, Heverton, Gutemberg, Matheus e Marcos| Sim
Pegar dados das API | Backend: Coleta e Armazenamento, Desenvolver scripts em Python para consumir APIs selecionadas | [#2](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355813&issue=ES2-UFPI%7CMeuPlebiscito%7C2) | 5 | Kauã | Sim
Tela para exibir dados| Frontend: Exibição Básica, Criar página React com tabela responsiva que lista parlamentares | [#3](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355876&issue=ES2-UFPI%7CMeuPlebiscito%7C3) | 3 | Gutemberg | Sim
Tratamento de Dados | Padronizar dados e criar filtros básicos | [#4](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355914&issue=ES2-UFPI%7CMeuPlebiscito%7C4) | 3 | Marcos Vitor | Sim
Autenticação e Conexão| Configurar autenticação nas APIs e implementar sistema de retentativas em caso de falha | [#5](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355944&issue=ES2-UFPI%7CMeuPlebiscito%7C5) | 5 | Matheus | Não
Criar sistema de automação | Usar para rodar scripts de coleta diariamente | [#6](https://github.com/orgs/ES2-UFPI/projects/63/views/1?pane=issue&itemId=110355973&issue=ES2-UFPI%7CMeuPlebiscito%7C6) | 6 | Heverton | Não
... | ... | ... | ... | ... |  

<!--EndFragment-->

## Avaliação do Desempenho<html><body>
<!--StartFragment-->
Membro | Desempenho | Avaliação
-- | -- | --
Kauã Machado | Trabalhou ativamente no back-end, conforme a Issue #2 entregando os pontos de coleta e armazenamento da API| 1.15
Gutemberg Portea | Responsável pelo front-end da aplicação, conforme a Issue #3, desenvolvendo a exibição de telas| 1.15
Marcos Vitor| Responsável pelo tratamento de dados da API, Issue #4| 0.9
Heverton Macedo| Responsável por scripts de automação, Issue #6, a atividade foi discutida e cancelada por meio de uma reunião, atuou também como na gestão da equipe como lider da sprint | 0.9
Matheus Kaiky| Responsável pela autenticação e conexão da API, Issue #5, a atividade foi discutida e cancelada por meio de uma reunião| 0.9
... | ... | ...

<!--EndFragment-->
## Sprint Review
### Planejado
* Definição de fontes de dados 
* Coleta e armazenamento de dados 
* Tratamento de dados
* Autentificação e conexão (cancelada)
* Automação (cancelada)
### Implementado
* Definição das fontes de dados
* Coleta e armazenamento de dados
* Tratamento de dados
## Sprint Retrospective
A primeira sprint de desenvolvimento do Meu Plebiscito conseguiu entregar as principais atividades previstas para a sprint, atividades tiveram de ser replanejadas para garantir a entrega do protótipo no tempo estimando e a equipe se mostrou comprometida com o projeto.
### Problemas
* Falta de conhecimento profundo das ferramentas
* Dificuldade na integração do Frontend com Backend
* Problemas com o git; permissões e configuração do projeto
* ...
### Ações
* Capacitação dos membros por estudos e prática no projeto
* Resolução do problema do git por meio de conversa em aula com o professor

# 2º Iteração
## Informações do Sprint<html><body>
<!--StartFragment-->
Descrição | Valor
-- | --
Data de Início | DD/MM/2025
Data de Término | 23/12/2025
Total de Pontos | 24
Duração | 14 dias
Líder | XXXXX

<!--EndFragment-->
## História Planejada do Sprint<html><body>
<!--StartFragment-->
Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada
-- | -- | -- | -- | -- | --
Pesquisar tecnologia e projetar a interface do usuário (UI) | Definir abordagem (API ou modelo próprio), mapear dicionário inicial de "juridiquês", desenhar mockups da tela| #X | 3 | -- | Não
Desenvolver o backend de simplificação de texto | Desenvolver o módulo de comunicação com a API de IA, criar o endpoint POST /api/simplify-text., testar o endpoint isoladamente | #X | 6 | -- | Não
Desenvolver o frontend e integrar com o backend| Implementar o componente de UI, conectar o frontend ao endpoint da API, adicionar tratamento de loading e erros | #X | 6 | -- | Não
Definir dados e prototipar a visualização| Escolher os tipos de gráficos, escolher a biblioteca de visualização (ex: Chart.js), criar um arquivo de dados de exemplo (mock-data.json) | #X | 3 | -- | Não
Desenvolver componentes de gráficos estáticos| Criar componentes reutilizáveis, renderizar os gráficos com os dados mockados, montar a página do dashboard | #X | 5 | -- | Não
Adicionar interatividade e integrar com dados dinâmicos |  Implementar tooltips, filtros e cliques, substituir dados mock por chamada à API real | #X | 5 | -- | Não
... | ... | ... | ... | ... |  

<!--EndFragment-->

## Avaliação do Desempenho<html><body>
<!--StartFragment-->
Membro | Desempenho | Avaliação
-- | -- | --
Kauã Machado | -- | --
Gutemberg Portea | -- | --
Marcos Vitor| -- | --
Heverton Macedo| -- | --
Matheus Kaiky| -- | --
... | ... | ...

<!--EndFragment-->
## Sprint Review
### Planejado
* ...
### Implementado
* ...
## Sprint Retrospective
* ...
### Problemas
* ...
### Ações
* ...
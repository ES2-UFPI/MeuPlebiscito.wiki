# Visão Geral

## 1. Organização do Sistema

O sistema adota o padrão arquitetural **MVC (Model-View-Controller)**:

- **Model:** Gerenciamento e manipulação de dados, integração com APIs externas.
- **View:** Interface gráfica do usuário, focada em experiência e acessibilidade.
- **Controller:** Coordenação entre a View e o Model, aplicando as regras de negócio.

## 2. Módulos do Sistema

- **Frontend (React.js)** – Responsável pela interface do usuário e interações.
- **Backend  (FastAPI)**  – Gerencia regras de negócio, integrações e persistência de dados.
**Banco de Dados (Firebase/Firestore)** – Armazena dados de usuários e cache de informações políticas.
**Serviços Externos (APIs Governamentais, LLM para simplificação de texto)** – Fontes de dados e processamento adicional.

## 3. Divisão em Módulos/Sub-sistemas
| Módulo             | Responsabilidade                                    | Tecnologias/Integrações       |
|--------------------|-----------------------------------------------------|-------------------------------|
| Autenticação       | Login, cadastro e gestão de perfis.                 | Serviço de autenticação       |
| Consulta de Dados  | Busca e filtragem de informações políticas.         | Integração com bases de dados públicas |
| Visualização       | Exibição de dados em gráficos e tabelas.            | Bibliotecas de visualização de dados |
| Exportação         | Geração de relatórios (PDF, CSV, Excel).            | Ferramentas de geração de documentos |
| Simplificação IA   | Processamento de textos jurídicos complexos.        | Plataforma de inteligência artificial |

### 4. Regras de Comunicação
- **Frontend ↔ Backend**: Comunicação via **REST/JSON** (requisições assíncronas).
- **Backend ↔ Banco de Dados**: Operações **CRUD** via **Firebase SDK**.
- **Backend ↔ APIs Externas**: Consumo de dados políticos via **HTTP requests**.
- **Backend ↔ Serviço de IA**: Chamadas à **API de LLM** para simplificação textual.

### 5. Padrão Arquitetural Adotado: MVC Adaptado
- **Model (Firebase/FastAPI)**: Gerencia dados e lógica de negócio.
- **View (React.js)**: Renderização dinâmica de componentes.
- **Controller (FastAPI)**: Intermediário entre requisições frontend e modelos.
- **Adaptação**: Uso de **Microserviços** para módulos independentes (ex: Autenticação vs. Consulta de Dados).


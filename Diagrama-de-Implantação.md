# Diagrama de Implantação
![Diagrama de Implementação](DiagraImplementacao.png)
# Diagrama de Implementação - Explicação

Este diagrama representa a arquitetura de um sistema completo com frontend, backend, banco de dados e integrações externas.Integração

## Componentes Principais

### 🖥️ Frontend (Vercel)
- **Tecnologia**: `React.js`
- **Hospedagem**: Vercel
- **Função**: Interface do usuário  pela comunicação com o backend via HTTPS utilizando REST APIs e troca de dados em JSON.

### 🔧 Backend (Render)
- **Tecnologia**: `FastAPI` (Python)
- **Hospedagem**: Render
- **Função**: Gerencia a lógica de negócio, autenticação de usuários e operações no banco de dados.
- **Serviço**: `Firebase Auth` para autenticação e control

### 🗃️ Banco de Dados (Firebase)
- **Serviço**: `Firestore` (NoSQL)
- **Função**: Permite operações de CRUD (Create, Read, Update, Delete) para armazenar e recuperar informações.

### 🌐 Integrações Externas
- **Componentes**:
  - `APIs Governamentais`
  - `AI LLM` (Modelos de Linguagem)
- **Função**: Dados e para funcionalidades baseadas em inteligência artificial.

## Fluxos de Comunicação

| Origem → Destino         | Protocolo/Formato       | Finalidade                          |
|--------------------------|-------------------------|-------------------------------------|
| Frontend → Backend       | HTTPS/REST/JSON         | Comunicação entre UI e lógica de negócios            |
| Backend → Firebase Auth  |HTTPS / API Call                      | Autenticação de usuários            |
| Backend → Firestore      | HTTPS / CRUD                   | Persistência e recuperação de dados               |
| Backend → APIs Externas  | HTTPS/API Calls         | Integração com serviços externos    |
  

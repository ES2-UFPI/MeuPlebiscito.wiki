# Visão Geral

## Organização do Sistema

O sistema adota o padrão arquitetural **MVC (Model-View-Controller)**:

- **Model:** Gerenciamento e manipulação de dados, integração com APIs externas.
- **View:** Interface gráfica do usuário, focada em experiência e acessibilidade.
- **Controller:** Coordenação entre a View e o Model, aplicando as regras de negócio.

## Módulos do Sistema

- Frontend Web (React.js)
- Backend API Gateway (Node.js + Express)
- Integração com APIs Oficiais (Senado, Câmara, TSE)
- Serviço de NLP/IA para Simplificação de Conteúdos

## Comunicação entre Módulos

- Comunicação via **REST APIs** com autenticação JWT.
- Serviços externos integrados para atualização automática de dados políticos.

---

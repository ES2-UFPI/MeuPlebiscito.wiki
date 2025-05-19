# Detalhamento Backend

## Estrutura Principal

```bash
backend/
└── app/                    # Ponto central da aplicação
    ├── auth/               # Tudo relacionado a autenticação
    ├── data/               # Processamento de dados políticos
    ├── export/             # Geração de relatórios
    ├── nlp/                # Integração com IA (NLP)
    ├── shared/             # Recursos compartilhados
    ├── tests/              # Testes de alto nível
    ├── main.py             # Ponto de entrada
    ├── dependencies.py     # Injeção de dependências
    └── startup_events.py   # Configurações iniciais
```
## Modulos

```bash
backend/
└── app/
    ├── auth/                 # login, cadastro, Firebase auth
    │   ├── routes.py         # Rotas de autenticação
    │   ├── service.py        # Lógica de negócio
    │   ├── firebase.py       # Firebase-specific auth
    │   ├── schemas.py        # Pydantic models
    │   └── tests/            # Testes do módulo
    │       ├── test_routes.py
    │       └── test_service.py
    │
    ├── data/                 # consultas e filtragem de dados Dados Políticos
    │   ├── routes.py         # Rotas de dados políticos
    │   ├── service.py        # Processamento de dados
    │   ├── external_api.py   # Cliente das APIs governamentais
    │   ├── schemas.py        # Modelos de validação
    │   ├── repositories/     # Persistência de dados
    │   │   └── political_data_repo.py
    │   └── tests/
    │       ├── integration/  # Testes de integração
    │       └── unit/
    │
    ├── export/               # geração de relatórios (PDF, CSV)
    │   ├── routes.py         # Rotas de exportação
    │   ├── service.py        # Geração de relatórios
    │   ├── formatters/       # Formatadores específicos
    │   │   ├── pdf.py
    │   │   ├── csv.py
    │   │   └── excel.py
    │   └── tests/
    │
    ├── nlp/                  # integração com LLM
    │   ├── routes.py         # Rotas de processamento NLP
    │   ├── llm_client.py     # Cliente do serviço de IA
    │   ├── service.py        # Adaptação de textos
    │   ├── schemas.py        # Modelos de requisição/resposta
    │   └── tests/
    │
    ├── shared/               # utilitários, conexões, configs
    │   ├── config.py         # Configurações globais
    │   ├── dependencies.py   # Injeção de dependências
    │   ├── firebase.py       # Cliente Firebase comum
    │   ├── exceptions.py     # Handlers de erros customizados
    │   ├── middleware/       # Middlewares globais
    │   │   ├── logging.py
    │   │   └── auth.py
    │   ├── utils.py          # Helpers genéricos
    │   └── tests/
    │
    ├── tests/                # Testes dos Módulos
    │   ├── conftest.py       # Fixtures globais
    │   └── integration/      # Testes E2E
    │
    ├── main.py               # App FastAPI principal
    ├── dependencies.py       # Injeção de dependências globais
    └── startup_events.py     # Eventos de inicialização
```

-
## Serviços Externos

-

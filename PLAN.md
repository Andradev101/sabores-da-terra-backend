# Sabores da Terra — PLAN.md

**Especificação técnica do backend e plano de implementação**

| Informação | Valor |
|---|---|
| Projeto | Sabores da Terra |
| Versão | 1.1 |
| Data | 15/11/2026 |
| Backend | Python + FastAPI |
| Banco de dados | PostgreSQL |
| ORM | SQLAlchemy 2 |
| Migrações | Alembic |
| Infraestrutura | Docker + Docker Compose |
| Ambiente local | Python venv |
| Frontend | React 19 + Vite 8 |
| Gerenciador frontend | pnpm |
| Status | Especificação proposta, sujeita à validação |

---

# 1. Objetivo do projeto

Desenvolver o backend do sistema **Sabores da Terra**, fornecendo uma API REST responsável pela autenticação, autorização, gerenciamento de clientes, produtos, pedidos, usuários, dashboard e relatórios.

O backend deverá utilizar FastAPI e PostgreSQL, com arquitetura em camadas, separação de responsabilidades, validação de dados, integridade transacional e documentação OpenAPI.

O desenvolvimento deverá considerar o frontend já existente, evitando alterações desnecessárias na interface e preservando a compatibilidade entre os contratos de comunicação.

## 1.1. Contexto do frontend

O frontend conhecido utiliza:

- React 19.
- Vite 8.
- React Router.
- Tailwind CSS 4.
- pnpm.

Módulos existentes:

- Dashboard.
- Clientes.
- Produtos.
- Pedidos.
- Relatórios.
- Usuários.

Atualmente, existe um modo de demonstração controlado por:

```env
VITE_DEMO_MODE=true
```

Esse modo utiliza `sessionStorage` e dados fictícios.

A navegação do frontend já foi validada em produção. Entretanto, o backend real ainda não foi inspecionado nem implementado dentro deste escopo.

## 1.2. Diretriz fundamental

**O frontend existente é a referência para a definição dos contratos de integração.**

Os endpoints, entidades, campos e estruturas apresentados neste documento são propostas técnicas, não contratos já existentes.

Antes de implementar qualquer funcionalidade, o agente deverá:

1. Inspecionar a estrutura atual do repositório.
2. Identificar os formulários e seus campos.
3. Analisar os serviços, providers, contexts e mocks existentes.
4. Identificar os formatos de entrada e saída utilizados pelo frontend.
5. Comparar os requisitos deste documento com a implementação existente.
6. Documentar incompatibilidades e dúvidas.
7. Validar as decisões necessárias antes de estabelecer contratos definitivos.

A fonte de verdade dos contratos será o OpenAPI versionado e validado por testes de integração frontend-backend.

---

# 2. Escopo funcional

O backend deverá contemplar os seguintes módulos:

| Módulo | Funcionalidades |
|---|---|
| Autenticação | Login, logout, identificação do usuário e autorização |
| Clientes | Cadastro, consulta, edição, busca, paginação e desativação |
| Produtos | Cadastro, consulta, edição, categorias, preços e ativação/desativação |
| Pedidos | Criação, edição, itens, cálculo de valores, confirmação e cancelamento |
| Usuários | Cadastro administrativo, edição, perfis e ativação/desativação |
| Dashboard | Indicadores consolidados e filtros |
| Relatórios | Vendas por período, produtos e clientes |

## 2.1. Restrições de escopo

As seguintes restrições são obrigatórias:

- Não implementar controle de estoque.
- Não implementar movimentações de estoque.
- Não implementar reservas de produtos.
- Não implementar entradas ou saídas de produtos.
- Não implementar baixa ou estorno de estoque.
- Não permitir que a criação de um pedido represente automaticamente faturamento.
- Não permitir confirmação automática de pedidos.
- Não permitir que usuários sem autorização administrativa confirmem pedidos.

A quantidade informada nos itens de um pedido representa unidades comercializadas, e não saldo físico disponível.

---

# 3. Regras de negócio obrigatórias

Esta seção possui prioridade sobre sugestões genéricas de implementação.

O agente deverá preservar integralmente as regras descritas abaixo.

## 3.1. Pedidos

Todo pedido deverá possuir um dos seguintes estados:

- `PENDENTE`
- `CONFIRMADO`
- `CANCELADO`

Todo pedido recém-criado deverá iniciar obrigatoriamente como `PENDENTE`.

A criação de um pedido não significa que o pagamento foi recebido.

### Transições permitidas

```text
PENDENTE
   |
   |--- CONFIRMADO
   |
   |--- CANCELADO
```

Regras:

1. Somente pedidos `PENDENTE` podem ser editados.
2. Somente pedidos `PENDENTE` podem ser cancelados.
3. Somente usuários autenticados com papel `ADMIN` podem confirmar pedidos.
4. A confirmação depende da verificação manual do recebimento do pagamento.
5. A confirmação não representa processamento automático de pagamento.
6. Pedidos `CONFIRMADO` não podem ser cancelados ou reabertos.
7. Pedidos `CANCELADO` não podem ser reabertos.
8. Pedidos confirmados e cancelados são estados finais.
9. Tentativas de transições inválidas devem retornar HTTP 409.
10. Falta de autorização deve retornar HTTP 403.

## 3.2. Confirmação de pedidos

Ao confirmar um pedido, o backend deverá:

1. Verificar a identidade do usuário autenticado.
2. Verificar se o usuário possui papel `ADMIN`.
3. Verificar se o pedido existe.
4. Verificar se o pedido está `PENDENTE`.
5. Atualizar o status para `CONFIRMADO`.
6. Registrar a data e hora da confirmação.
7. Registrar o usuário responsável pela confirmação.
8. Persistir todas as alterações na mesma transação.

Campos obrigatórios:

```text
confirmed_at
confirmed_by
```

`confirmed_at` deverá utilizar `TIMESTAMPTZ`, com horário do servidor.

`confirmed_by` deverá possuir relacionamento com a tabela `users`.

A confirmação deverá ser atômica e protegida contra concorrência.

Uma nova tentativa de confirmação não poderá sobrescrever a data ou o responsável pela confirmação original.

## 3.3. Cancelamento de pedidos

O cancelamento deverá:

1. Verificar se o pedido existe.
2. Verificar se está `PENDENTE`.
3. Atualizar o status para `CANCELADO`.
4. Registrar `cancelled_at`.
5. Persistir a operação de maneira transacional.

Não deverá existir qualquer movimentação de estoque.

Uma tentativa de cancelamento de um pedido confirmado deverá retornar HTTP 409.

Uma repetição do cancelamento de um pedido já cancelado deverá seguir uma política idempotente definida no OpenAPI.

## 3.4. Cálculo financeiro dos pedidos

O backend será responsável por calcular todos os valores financeiros.

Regras:

- Nunca confiar no total enviado pelo frontend.
- Calcular o subtotal de cada item no servidor.
- Calcular o total do pedido no servidor.
- Utilizar `Decimal` para operações monetárias.
- Persistir valores monetários como `NUMERIC(12,2)`.
- Registrar o preço unitário aplicado no momento da criação do item.
- Preservar o preço histórico dos itens após a confirmação.

Fórmulas:

```text
subtotal_item = quantidade * preco_unitario

total_pedido = SUM(subtotal_item)
```

O preço unitário armazenado no item deverá representar um snapshot do preço aplicado naquele pedido.

Alterações futuras no cadastro do produto não poderão modificar pedidos anteriores.

## 3.5. Regra de faturamento

Esta é uma das regras mais importantes do sistema.

**Faturamento significa exclusivamente a soma dos pedidos CONFIRMADOS.**

```sql
SELECT SUM(total)
FROM orders
WHERE status = 'CONFIRMADO';
```

Para filtros por período, deverá ser utilizada a data de confirmação:

```sql
WHERE status = 'CONFIRMADO'
AND confirmed_at >= :start_date
AND confirmed_at < :end_date;
```

Nunca utilizar `created_at` como referência temporal do faturamento.

Pedidos `PENDENTE` e `CANCELADO` não entram em:

- Faturamento.
- Indicadores financeiros.
- Rankings de vendas faturadas.
- Relatórios de vendas confirmadas.
- Séries temporais de faturamento.

### Exemplo obrigatório

Um pedido criado em 30/10 e confirmado em 02/11 deverá:

- Não integrar o faturamento de outubro.
- Integrar o faturamento de novembro.

Um pedido confirmado e posteriormente consultado em relatórios deverá sempre permanecer contabilizado conforme sua data original de confirmação.

Dashboard e relatórios deverão compartilhar a mesma definição de faturamento e os mesmos critérios de agregação.

## 3.6. Concorrência

O sistema deverá impedir que operações simultâneas provoquem transições inconsistentes.

Exemplo:

Dois administradores tentam confirmar ou cancelar o mesmo pedido simultaneamente.

O resultado deverá ser exatamente uma transição válida.

Implementar proteção utilizando:

- `SELECT ... FOR UPDATE`; ou
- `UPDATE` condicional dentro de transação.

Adicionar testes de concorrência para confirmação e cancelamento.

---

# 4. Arquitetura técnica

Adotar arquitetura em camadas, separando responsabilidades.

## 4.1. Fluxo arquitetural

```text
React Frontend
      |
      | HTTPS / JSON
      |
FastAPI
      |
      |-- Routers
      |-- Dependencies
      |-- Pydantic Schemas
      |
Services
      |
      |-- Regras de negócio
      |-- Validações
      |-- Transações
      |
Repositories
      |
      |-- SQLAlchemy 2
      |
PostgreSQL
```

## 4.2. Responsabilidades

### Routers

Responsáveis por:

- Expor endpoints.
- Receber requisições HTTP.
- Validar dependências de autenticação.
- Validar permissões.
- Receber e retornar schemas.
- Encaminhar operações para os services.

Não implementar regras de negócio ou consultas SQL diretamente nos routers.

### Services

Responsáveis por:

- Regras de negócio.
- Orquestração das operações.
- Validações de domínio.
- Controle de transações.
- Regras de autorização específicas da operação.
- Cálculos financeiros.
- Transições de status.

### Repositories

Responsáveis por:

- Consultas ao banco.
- Inserções.
- Atualizações.
- Exclusões ou desativações.
- Operações de persistência.
- Consultas especializadas para relatórios.

Não implementar regras de negócio nos repositories.

### Models

Representam as entidades persistidas no PostgreSQL utilizando SQLAlchemy 2.

### Schemas

Utilizar Pydantic para:

- Validar dados de entrada.
- Definir contratos de saída.
- Controlar campos obrigatórios e opcionais.
- Evitar exposição de informações sensíveis.

## 4.3. Decisões arquiteturais

- Preferir uma pilha síncrona consistente.
- Utilizar operações assíncronas somente quando houver justificativa.
- Utilizar SQLAlchemy 2.
- Utilizar Alembic para migrações.
- Utilizar Pydantic Settings para configurações.
- Utilizar UUID como identificador padrão.
- Utilizar timestamps com timezone.
- Armazenar datas em UTC.
- Utilizar constraints e índices no banco.
- Manter documentação OpenAPI atualizada.

---

# 5. Estrutura sugerida do backend

```text
backend/
│
├── app/
│   ├── main.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   └── logging.py
│   │
│   ├── db/
│   │   ├── session.py
│   │   └── base.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── client.py
│   │   ├── category.py
│   │   ├── product.py
│   │   ├── order.py
│   │   ├── order_item.py
│   │   └── audit_log.py
│   │
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── user.py
│   │   ├── client.py
│   │   ├── product.py
│   │   ├── category.py
│   │   ├── order.py
│   │   ├── dashboard.py
│   │   └── report.py
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       ├── auth.py
│   │       ├── users.py
│   │       ├── clients.py
│   │       ├── products.py
│   │       ├── orders.py
│   │       ├── dashboard.py
│   │       └── reports.py
│   │
│   ├── services/
│   │   ├── auth_service.py
│   │   ├── user_service.py
│   │   ├── client_service.py
│   │   ├── product_service.py
│   │   ├── order_service.py
│   │   ├── dashboard_service.py
│   │   └── report_service.py
│   │
│   └── repositories/
│       ├── user_repository.py
│       ├── client_repository.py
│       ├── product_repository.py
│       ├── order_repository.py
│       ├── dashboard_repository.py
│       └── report_repository.py
│
├── alembic/
│   └── versions/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── api/
│   ├── contract/
│   └── conftest.py
│
├── .env.example
├── .gitignore
├── Dockerfile
├── compose.yaml
├── alembic.ini
├── pyproject.toml
└── README.md
```

A estrutura poderá ser adaptada caso a inspeção do repositório indique uma organização melhor. Entretanto, a separação entre routers, services e repositories deverá ser preservada.

---

# 6. Modelo de dados proposto

O modelo abaixo é uma referência inicial. Antes de criar as migrações, comparar os campos com os formulários reais do frontend.

## 6.1. Users

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR | Obrigatório |
| email | VARCHAR | Único |
| password_hash | VARCHAR | Hash Argon2id |
| role | VARCHAR | Papel do usuário |
| active | BOOLEAN | Ativação |
| created_at | TIMESTAMPTZ | Data de criação |

Papéis inicialmente propostos:

- ADMIN
- OPERADOR
- GESTOR

As permissões de cada perfil deverão ser validadas antes da implementação.

Nunca retornar `password_hash` nas respostas da API.

## 6.2. Clients

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR | Obrigatório |
| email | VARCHAR | Opcional |
| phone | VARCHAR | Opcional |
| document | VARCHAR | Opcional |
| active | BOOLEAN | Ativação |
| created_at | TIMESTAMPTZ | Data de criação |

Aplicar unicidade ao documento quando aplicável e após validação dos requisitos reais.

Considerar LGPD e minimização dos dados pessoais.

## 6.3. Categories

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR | Único |
| active | BOOLEAN | Ativação |

Relacionamento: uma categoria poderá possuir vários produtos.

## 6.4. Products

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| sku | VARCHAR | Único |
| name | VARCHAR | Obrigatório |
| category_id | UUID | FK opcional |
| price | NUMERIC(12,2) | Maior ou igual a zero |
| active | BOOLEAN | Ativação |

Não adicionar campos de estoque.

Não implementar controle de saldo físico.

## 6.5. Orders

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| order_number | VARCHAR | Único |
| client_id | UUID | FK |
| created_by | UUID | FK para users |
| status | VARCHAR | PENDENTE, CONFIRMADO ou CANCELADO |
| total | NUMERIC(12,2) | Calculado pelo backend |
| created_at | TIMESTAMPTZ | Criação |
| confirmed_at | TIMESTAMPTZ | Confirmação |
| confirmed_by | UUID | FK para users |
| cancelled_at | TIMESTAMPTZ | Cancelamento |

Os campos de confirmação e cancelamento deverão ser preenchidos exclusivamente nas respectivas transições.

## 6.6. Order Items

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| order_id | UUID | FK |
| product_id | UUID | FK |
| quantity | INTEGER | Maior que zero |
| unit_price | NUMERIC(12,2) | Snapshot do preço |
| subtotal | NUMERIC(12,2) | Calculado pelo backend |

O preço histórico deverá ser preservado.

Não implementar baixa de estoque.

## 6.7. Audit Logs

| Campo | Tipo sugerido | Regra |
|---|---|---|
| id | UUID | PK |
| actor_id | UUID | Usuário responsável, quando aplicável |
| action | VARCHAR | Ação executada |
| entity | VARCHAR | Entidade afetada |
| entity_id | UUID | Identificador da entidade |
| timestamp | TIMESTAMPTZ | Data e hora |

A auditoria deverá registrar operações relevantes, especialmente:

- Login e eventos de autenticação relevantes.
- Criação de usuários.
- Alterações de permissões.
- Criação de pedidos.
- Confirmação de pedidos.
- Cancelamento de pedidos.
- Alterações cadastrais relevantes.

Nunca registrar senhas, tokens ou outros segredos.

## 6.8. Integridade do banco

Utilizar:

- UUID como identificador.
- Foreign Keys explícitas.
- Constraints de unicidade.
- Constraints de valores.
- Índices para campos de pesquisa.
- Timestamps timezone-aware.
- Valores monetários com NUMERIC.
- Relacionamentos consistentes.

Avaliar soft delete para clientes e produtos referenciados por pedidos.

---

# 7. Contrato REST proposto

Prefixo:

```text
/api/v1
```

Todos os endpoints deverão ser documentados no OpenAPI.

## 7.1. Autenticação

| Método | Endpoint | Descrição |
|---|---|---|
| POST | /auth/login | Autenticar usuário |
| GET | /auth/me | Consultar usuário autenticado |
| POST | /auth/logout | Encerrar autenticação |

## 7.2. Clientes

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /clients | Listar clientes |
| POST | /clients | Criar cliente |
| GET | /clients/{id} | Consultar cliente |
| PATCH | /clients/{id} | Atualizar cliente |
| DELETE | /clients/{id} | Desativar ou excluir conforme regra |

A listagem deverá suportar:

- Busca textual.
- Paginação.
- Filtros necessários ao frontend.

## 7.3. Produtos

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /products | Listar produtos |
| POST | /products | Criar produto |
| GET | /products/{id} | Consultar produto |
| PATCH | /products/{id} | Atualizar produto |
| DELETE | /products/{id} | Desativar ou excluir conforme regra |

Filtros propostos:

- Nome.
- SKU.
- Categoria.
- Status de ativação.
- Paginação.

## 7.4. Pedidos

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /orders | Listar pedidos |
| POST | /orders | Criar pedido |
| GET | /orders/{id} | Consultar pedido |
| PATCH | /orders/{id} | Editar pedido pendente |
| PATCH | /orders/{id}/confirm | Confirmar pedido |
| POST | /orders/{id}/cancel | Cancelar pedido pendente |

Filtros propostos:

- Período.
- Status.
- Cliente.
- Número do pedido.

A confirmação deverá ser exclusiva de ADMIN.

## 7.5. Usuários

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /users | Listar usuários |
| POST | /users | Criar usuário |
| GET | /users/{id} | Consultar usuário |
| PATCH | /users/{id} | Atualizar usuário |

As operações administrativas deverão respeitar a matriz de permissões.

## 7.6. Dashboard

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /dashboard/summary | Indicadores consolidados |

O faturamento deverá considerar exclusivamente pedidos confirmados por `confirmed_at`.

## 7.7. Relatórios

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /reports/sales | Vendas por período |
| GET | /reports/products | Vendas por produto |
| GET | /reports/clients | Vendas por cliente |

Todos os relatórios financeiros deverão considerar exclusivamente pedidos `CONFIRMADO`.

Utilizar `confirmed_at` como referência temporal.

## 7.8. Healthchecks

| Método | Endpoint | Descrição |
|---|---|---|
| GET | /health/live | Verificar se a aplicação está ativa |
| GET | /health/ready | Verificar disponibilidade das dependências |

## 7.9. Convenções da API

Definir e documentar:

- JSON como formato de comunicação.
- UUID em formato string.
- Datas ISO 8601 em UTC.
- Convenção de nomes snake_case ou camelCase conforme integração com o frontend.
- Respostas de erro padronizadas.
- Paginação consistente.

Formato proposto para paginação:

```json
{
  "items": [],
  "page": 1,
  "page_size": 20,
  "total": 0
}
```

Formato proposto para erros:

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Recurso não encontrado",
  "details": null
}
```

Códigos HTTP esperados:

| Código | Utilização |
|---|---|
| 200 | Operação realizada |
| 201 | Recurso criado |
| 204 | Operação sem conteúdo de resposta |
| 400 | Requisição inválida |
| 401 | Não autenticado |
| 403 | Sem autorização |
| 404 | Recurso inexistente |
| 409 | Conflito de estado ou integridade |
| 422 | Erro de validação |
| 500 | Erro interno |

Documentação disponível em:

```text
/docs
/openapi.json
```

---

# 8. Autenticação e segurança

## 8.1. Senhas

Utilizar Argon2id para hash de senhas.

Nunca armazenar senhas em texto puro.

Nunca retornar hashes nas respostas.

## 8.2. Autenticação

A estratégia preferencial para o frontend browser é utilizar cookies com:

- HttpOnly.
- Secure em produção.
- SameSite adequado.
- Proteção CSRF quando necessária.

Como alternativa, poderá ser utilizado access token de curta duração em memória, com renovação controlada.

Não armazenar tokens sensíveis em `localStorage` sem uma análise explícita de risco.

## 8.3. Autorização

Toda autorização deverá ser validada no backend.

A interface React não é uma camada de segurança.

Mesmo que um botão esteja oculto no frontend, o backend deverá impedir operações não autorizadas.

## 8.4. Proteções adicionais

Implementar:

- Rate limiting para login.
- Política segura de autenticação.
- CORS restrito.
- Proteção CSRF quando aplicável.
- Logs estruturados.
- Auditoria de operações relevantes.
- Segregação de permissões.
- Proteção contra exposição de informações sensíveis.

## 8.5. Matriz inicial de permissões

Os perfis definitivos ainda precisam ser validados.

Regra já definida:

| Operação | ADMIN | Outros perfis |
|---|---|---|
| Confirmar pedido | Permitido | Proibido |

As demais permissões de `OPERADOR` e `GESTOR` deverão ser acordadas antes da implementação definitiva.

---

# 9. Ambiente de desenvolvimento

Utilizar Python venv para desenvolvimento local.

## 9.1. Criação do ambiente

```bash
cd backend

python3 -m venv .venv

source .venv/bin/activate

python -m pip install --upgrade pip
```

No Windows:

```powershell
.venv\Scripts\activate
```

## 9.2. Dependências propostas

```bash
python -m pip install fastapi "uvicorn[standard]" sqlalchemy "psycopg[binary]" alembic pydantic-settings "pwdlib[argon2]" pyjwt python-multipart

python -m pip install pytest httpx pytest-cov ruff
```

As versões deverão ser fixadas antes do primeiro release.

Manter arquivo de dependências reproduzível no repositório.

Não instalar dependências exclusivamente dentro do container sem registrá-las no projeto.

## 9.3. Execução local

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

---

# 10. Docker e PostgreSQL

## 10.1. Dockerfile

O Dockerfile deverá:

1. Utilizar imagem Python slim suportada.
2. Definir diretório `/app`.
3. Instalar dependências com versões fixadas.
4. Copiar o código da aplicação.
5. Criar e utilizar usuário não-root.
6. Expor a porta 8000.
7. Executar Uvicorn com host `0.0.0.0`.

Em produção:

- Não utilizar `--reload`.
- Avaliar workers conforme infraestrutura.
- Configurar política de reinício.
- Não executar como root.

## 10.2. Docker Compose

Definir os serviços:

- `api`
- `db`

PostgreSQL deverá utilizar volume nomeado persistente.

Configurar:

- Healthcheck com `pg_isready`.
- Dependência da API em relação ao banco saudável.
- Variáveis de ambiente.
- Rede interna.
- Persistência de dados.

Em desenvolvimento:

```text
8000:8000
```

A porta 5432 não deverá ser publicada externamente em produção.

## 10.3. Migrações

Utilizar Alembic.

As migrações deverão ser executadas como etapa explícita de release.

Não executar migrações indiscriminadamente por todas as réplicas da aplicação.

Comando esperado:

```bash
alembic upgrade head
```

---

# 11. Configurações e variáveis de ambiente

Criar `.env.example` sem credenciais reais.

Variáveis propostas:

| Variável | Finalidade |
|---|---|
| DATABASE_URL | Conexão PostgreSQL |
| JWT_SECRET_KEY | Segredo de assinatura, se JWT for utilizado |
| JWT_ALGORITHM | Algoritmo de assinatura |
| ACCESS_TOKEN_EXPIRE_MINUTES | Expiração do token |
| CORS_ORIGINS | Origens autorizadas |
| ENVIRONMENT | Ambiente de execução |
| LOG_LEVEL | Nível de log |

Exemplo:

```env
DATABASE_URL=postgresql+psycopg://app_user:password@db:5432/sabores_db

JWT_SECRET_KEY=replace_with_secure_secret

JWT_ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=20

CORS_ORIGINS=http://localhost:5173

ENVIRONMENT=development

LOG_LEVEL=INFO
```

Regras:

- Nunca versionar segredos.
- Utilizar secret manager em produção.
- Validar variáveis obrigatórias na inicialização.
- Separar configurações por ambiente.
- Não utilizar segredos em variáveis públicas `VITE_`.

Adicionar ao `.gitignore`:

```gitignore
.venv/
.env
.env.*
!.env.example
__pycache__/
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/
```

---

# 12. Integração com o frontend

A integração deverá ocorrer de maneira gradual e controlada.

## 12.1. Descoberta

Antes de implementar os contratos:

1. Inspecionar `src/services/*`.
2. Inspecionar contexts e providers.
3. Identificar formulários.
4. Identificar validações.
5. Identificar os mocks.
6. Mapear os dados armazenados no frontend.
7. Identificar filtros, ordenações e paginações.
8. Identificar os fluxos de autenticação.
9. Documentar os formatos de requisição e resposta esperados.

Não inventar campos ou contratos sem verificar sua necessidade no frontend.

## 12.2. Configuração da API

Criar no frontend:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

Utilizar valores diferentes por ambiente.

Lembrar que variáveis `VITE_` são públicas e não podem armazenar segredos.

## 12.3. Cliente HTTP

Criar um cliente HTTP centralizado.

Deverá contemplar:

- Timeout.
- Tratamento de erros.
- Tratamento de 401.
- Tratamento de 403.
- Tratamento de 409.
- Tratamento de 422.
- Cancelamento de requisições.
- Estados de loading.
- Estados vazios.
- Estados de erro.

## 12.4. Migração dos mocks

Migrar gradualmente os seguintes módulos:

1. Autenticação.
2. Clientes.
3. Produtos.
4. Pedidos.
5. Usuários.
6. Dashboard.
7. Relatórios.

Preservar interfaces existentes sempre que possível.

## 12.5. Modo demonstração

Manter:

```env
VITE_DEMO_MODE=true
```

Exclusivamente para ambientes de demonstração.

O modo de demonstração deverá:

- Utilizar dados fictícios.
- Permanecer isolado dos dados reais.
- Não ser considerado autenticação válida.
- Não permitir acesso indevido à API real.

Em produção com dados reais, o modo deverá permanecer desativado.

## 12.6. CORS

Configurar as origens autorizadas explicitamente.

Considerar:

- Domínio de produção da Vercel.
- Previews autorizados.
- Ambiente local.

Se utilizar cookies, habilitar credenciais somente com origens explícitas.

---

# 13. Dashboard e relatórios

Todos os indicadores financeiros deverão compartilhar a mesma definição de faturamento.

## 13.1. Dashboard

Indicadores a validar com o frontend:

- Faturamento.
- Quantidade de pedidos confirmados.
- Vendas por período.
- Produtos mais vendidos.
- Clientes com maior volume de compras.

## 13.2. Relatórios

Relatórios propostos:

- Vendas por período.
- Vendas por produto.
- Vendas por cliente.

## 13.3. Regras de agregação

Para todas as métricas de vendas e faturamento:

```sql
WHERE status = 'CONFIRMADO'
```

Utilizar `confirmed_at` nos filtros temporais.

As métricas deverão excluir pedidos pendentes e cancelados.

Não duplicar fórmulas financeiras em diferentes módulos.

Centralizar as regras de agregação para evitar divergências entre dashboard e relatórios.

A exportação deverá respeitar os mesmos filtros e critérios dos dados exibidos.

---

# 14. Testes e qualidade

Utilizar:

- pytest.
- httpx.
- pytest-cov.
- Ruff.
- PostgreSQL descartável para integração.

## 14.1. Testes unitários

Cobrir:

- Validações.
- Cálculos financeiros.
- Operações com Decimal.
- Permissões.
- Regras de pedidos.
- Transições de status.
- Regras de faturamento.

## 14.2. Testes de integração

Cobrir:

- CRUD.
- Foreign Keys.
- Constraints.
- Unicidade.
- Migrações.
- Rollback.
- Transações.
- Concorrência na confirmação.
- Concorrência no cancelamento.

Não criar testes de movimentação ou controle de estoque.

## 14.3. Testes de API

Cobrir:

- Fluxos de sucesso.
- Erros 401.
- Erros 403.
- Erros 404.
- Erros 409.
- Erros 422.
- Paginação.
- Filtros.
- Respostas padronizadas.

## 14.4. Testes de segurança

Cobrir:

- Hash de senhas.
- Rate limiting.
- CORS.
- CSRF quando aplicável.
- Isolamento entre papéis.
- Proteção de endpoints.
- Ausência de dados sensíveis nos logs.

## 14.5. Testes de contrato

Validar:

- Payloads.
- Tipos.
- Campos obrigatórios.
- Campos opcionais.
- Respostas.
- Códigos HTTP.
- Compatibilidade com OpenAPI.

## 14.6. Testes E2E

Fluxo mínimo:

```text
Login
  |
  v
Cadastro de cliente
  |
  v
Cadastro de produto
  |
  v
Criação de pedido
  |
  v
Confirmação administrativa
  |
  v
Dashboard
  |
  v
Relatórios
```

## 14.7. Testes obrigatórios das regras de pedidos

Criar testes específicos para:

1. Pedido criado inicia como `PENDENTE`.
2. Pedido pendente não integra faturamento.
3. Pedido cancelado não integra faturamento.
4. Apenas ADMIN pode confirmar.
5. Usuário não ADMIN recebe 403 ao tentar confirmar.
6. Pedido confirmado não pode ser cancelado.
7. Pedido cancelado não pode ser confirmado.
8. Pedido confirmado não pode ser editado.
9. Pedido pendente pode ser editado.
10. Confirmação registra `confirmed_at` e `confirmed_by`.
11. Cancelamento registra `cancelled_at`.
12. Retentativas não sobrescrevem dados históricos.
13. Duas operações simultâneas não produzem transições inconsistentes.
14. Dashboard e relatórios apresentam os mesmos critérios financeiros.
15. Pedido criado em outubro e confirmado em novembro integra o faturamento de novembro.
16. A alteração posterior do preço de um produto não modifica o preço histórico do pedido.

## 14.8. CI

Configurar pipeline com:

- Lint.
- Formatação.
- Testes unitários.
- Testes de integração.
- Cobertura.
- Build da imagem Docker.
- Verificação de migrações.
- Verificação de dependências.

Priorizar cobertura das regras de negócio críticas, e não apenas um percentual global.

---

# 15. Implantação e operação

O ambiente de produção deverá contemplar:

1. PostgreSQL gerenciado ou container com persistência.
2. Backups automatizados.
3. Criptografia.
4. Acesso restrito ao banco.
5. Secret manager.
6. TLS.
7. CORS configurado.
8. Migrações controladas.
9. API em domínio HTTPS.
10. Healthchecks.
11. Monitoramento.
12. Logs estruturados.

## 15.1. Processo de publicação

```text
Preparação do ambiente
        |
        v
Configuração de secrets
        |
        v
Deploy em staging
        |
        v
Execução das migrações
        |
        v
Testes de integração
        |
        v
Publicação em produção
        |
        v
Smoke tests
        |
        v
Monitoramento
```

## 15.2. Smoke tests

Após publicação, verificar:

- `/health/live`
- `/health/ready`
- Login.
- Autenticação.
- CRUD controlado.
- Criação de pedido.
- Confirmação administrativa.
- Dashboard.
- Relatórios.

## 15.3. Continuidade operacional

Documentar:

- Política de backup.
- Testes de restauração.
- RPO.
- RTO.
- Procedimento de rollback.
- Procedimento de incidentes.
- Monitoramento de erros e latência.
- Monitoramento de conexões e espaço do banco.

---

# 16. Plano de implementação

O desenvolvimento deverá seguir as fases abaixo.

Não avançar automaticamente para fases que dependam de decisões ainda não validadas.

## Fase 0 — Descoberta e validação

Objetivo: compreender o frontend e estabelecer os contratos reais.

Entregáveis:

- Inventário do frontend.
- Mapeamento dos formulários.
- Mapeamento dos serviços.
- Mapeamento dos mocks.
- Identificação dos fluxos existentes.
- Dicionário de dados.
- Diagrama ER preliminar.
- OpenAPI preliminar.
- Lista de dúvidas e incompatibilidades.

Critério de aceite:

Os campos, relacionamentos e regras devem estar documentados e aprovados antes da implementação definitiva.

## Fase 1 — Fundação

Objetivo: preparar a infraestrutura do backend.

Entregáveis:

- FastAPI.
- Configurações.
- PostgreSQL.
- SQLAlchemy.
- Alembic.
- Dockerfile.
- Docker Compose.
- Healthchecks.
- Estrutura de testes.
- Pipeline inicial de CI.

Critério de aceite:

Aplicação inicializa, conecta ao banco, executa migrações e passa nos testes básicos.

## Fase 2 — Identidade e autorização

Objetivo: implementar autenticação e gerenciamento de usuários.

Entregáveis:

- Login.
- Logout.
- Identificação do usuário.
- Hash de senha.
- Autorização.
- RBAC.
- Cadastro administrativo.
- Ativação e desativação.

Critério de aceite:

Fluxos autenticados e testes 401/403 aprovados.

## Fase 3 — Cadastros

Objetivo: implementar clientes e produtos.

Entregáveis:

- CRUD de clientes.
- CRUD de produtos.
- Categorias, caso confirmadas no frontend.
- Busca.
- Paginação.
- Validações.
- Desativação.

Critério de aceite:

CRUD integrado ao banco e compatível com os formulários reais.

## Fase 4 — Pedidos

Objetivo: implementar o ciclo de vida completo dos pedidos.

Entregáveis:

- Criação de pedidos.
- Itens.
- Cálculos financeiros.
- Snapshots de preços.
- Edição de pedidos pendentes.
- Confirmação administrativa.
- Cancelamento de pedidos pendentes.
- Auditoria.
- Proteção contra concorrência.

Critério de aceite:

Todas as regras de negócio de pedidos aprovadas em testes.

Não implementar estoque.

## Fase 5 — Dashboard e relatórios

Objetivo: disponibilizar informações gerenciais.

Entregáveis:

- Dashboard.
- Indicadores.
- Relatórios de vendas.
- Relatórios de produtos.
- Relatórios de clientes.
- Filtros.
- Exportação, conforme validação do frontend.

Critério de aceite:

Os números apresentados deverão ser reconciliados com os pedidos confirmados.

## Fase 6 — Go-live

Objetivo: disponibilizar o backend em produção.

Entregáveis:

- Deploy.
- HTTPS.
- Configuração de secrets.
- Backup.
- Restauração testada.
- Observabilidade.
- Documentação.
- Testes E2E.
- Handoff técnico.

Critério de aceite:

Homologação completa e plano de suporte documentado.

---

# 17. Questões pendentes de validação

As seguintes questões precisam ser respondidas durante a Fase 0.

| ID | Questão | Status |
|---|---|---|
| Q01 | Quais campos dos formulários de clientes são obrigatórios? | Pendente |
| Q02 | Quais campos dos produtos são obrigatórios? | Pendente |
| Q03 | Quais campos dos pedidos são obrigatórios? | Pendente |
| Q04 | Quais são os perfis reais de usuário? | Pendente |
| Q05 | Quais permissões pertencem a cada perfil? | Pendente |
| Q06 | Confirmar ausência de controle de estoque. | Regra definida |
| Q07 | Existem requisitos fiscais ou emissão de documentos? | Pendente |
| Q08 | Existem integrações externas? | Pendente |
| Q09 | Quais filtros alimentam o dashboard? | Pendente |
| Q10 | Quais fórmulas são utilizadas nos relatórios? | Pendente |
| Q11 | Quais dados pessoais são estritamente necessários? | Pendente |
| Q12 | Qual será a política de retenção de dados? | Pendente |
| Q13 | Onde serão hospedados API e PostgreSQL? | Pendente |
| Q14 | Quem administrará backups e secrets? | Pendente |
| Q15 | Como será mantida a demonstração pública isolada? | Pendente |

---

# 18. Diretrizes para o agente de IA desenvolvedor

Estas instruções devem ser consideradas obrigatórias durante toda a implementação.

## 18.1. Antes de escrever código

1. Leia este arquivo integralmente.
2. Inspecione a estrutura do repositório.
3. Identifique se o frontend e o backend estão no mesmo repositório.
4. Analise os arquivos relevantes do frontend.
5. Identifique funcionalidades já implementadas.
6. Compare a implementação existente com este documento.
7. Liste dúvidas e incompatibilidades.
8. Apresente um plano de execução antes de iniciar alterações estruturais.

Não assumir que endpoints, campos ou modelos propostos já existem.

## 18.2. Durante a implementação

- Respeitar a arquitetura em camadas.
- Não colocar regras de negócio nos routers.
- Não colocar regras de negócio nos repositories.
- Centralizar regras de domínio nos services.
- Utilizar schemas Pydantic.
- Utilizar SQLAlchemy 2.
- Criar migrações com Alembic.
- Criar testes para novas funcionalidades.
- Atualizar OpenAPI.
- Preservar compatibilidade com o frontend.
- Não duplicar regras financeiras.
- Não adicionar funcionalidades fora do escopo sem autorização.

## 18.3. Restrições absolutas

O agente não deverá:

1. Implementar controle de estoque.
2. Criar campos de saldo de estoque.
3. Criar movimentações de estoque.
4. Criar reservas de produtos.
5. Realizar baixa automática de estoque.
6. Confirmar pedidos automaticamente.
7. Permitir confirmação por usuários que não sejam ADMIN.
8. Contabilizar pedidos pendentes no faturamento.
9. Contabilizar pedidos cancelados no faturamento.
10. Utilizar `created_at` como referência temporal do faturamento.
11. Confiar em totais enviados pelo frontend.
12. Armazenar senhas em texto puro.
13. Expor segredos ou tokens em respostas e logs.
14. Modificar contratos do frontend sem documentar e validar a alteração.
15. Criar migrações destrutivas sem avaliar os dados existentes e apresentar o impacto.

## 18.4. Processo de trabalho

Para cada funcionalidade implementada:

1. Explicar brevemente o objetivo.
2. Identificar os arquivos que serão criados ou modificados.
3. Implementar a funcionalidade.
4. Criar ou atualizar testes.
5. Executar os testes pertinentes.
6. Corrigir erros encontrados.
7. Atualizar a documentação.
8. Informar o resultado e eventuais pendências.

Não afirmar que uma funcionalidade está concluída sem executar os testes correspondentes.

Não ignorar falhas de testes para avançar de fase.

## 18.5. Gestão de decisões

Quando encontrar uma decisão não especificada:

- Não inventar regras de negócio.
- Não assumir permissões.
- Não criar campos sem justificativa.
- Não alterar contratos silenciosamente.
- Registrar a dúvida.
- Apresentar alternativas quando necessário.
- Solicitar validação quando a decisão impactar o domínio ou o frontend.

Decisões técnicas de baixo impacto poderão ser tomadas pelo agente, desde que respeitem a arquitetura e sejam documentadas.

---

# 19. Checklist de handoff

## Repositório e descoberta

- [ ] Acesso ao repositório.
- [ ] Instruções de execução do frontend.
- [ ] Branch principal estável.
- [ ] Inventário dos serviços e providers.
- [ ] Inventário dos mocks.
- [ ] Demonstração dos fluxos por módulo.

## Arquitetura e domínio

- [ ] Modelo ER aprovado.
- [ ] Dicionário de dados revisado.
- [ ] Regras de negócio aprovadas.
- [ ] Perfis e permissões definidos.
- [ ] Contratos OpenAPI aprovados.

## Desenvolvimento

- [ ] `.env.example` sem segredos.
- [ ] Docker Compose funcional.
- [ ] Migrações versionadas.
- [ ] Seeds exclusivamente fictícios.
- [ ] Testes automatizados.
- [ ] Pipeline CI.
- [ ] Documentação de execução.

## Produção

- [ ] Deploy documentado.
- [ ] HTTPS configurado.
- [ ] Backup configurado.
- [ ] Restauração testada.
- [ ] Observabilidade configurada.
- [ ] Procedimento de incidentes documentado.
- [ ] Rollback documentado.

## Aceite

- [ ] Integração frontend-backend validada.
- [ ] Testes E2E aprovados.
- [ ] Regras de pedidos validadas.
- [ ] Dashboard e relatórios reconciliados.
- [ ] Homologação realizada.
- [ ] Handoff técnico concluído.

---

# 20. Definição de pronto (Definition of Done)

Uma funcionalidade somente será considerada concluída quando:

1. Estiver implementada conforme as regras de negócio.
2. Estiver integrada à arquitetura definida.
3. Possuir validação de entrada e saída.
4. Possuir tratamento adequado de erros.
5. Possuir testes automatizados pertinentes.
6. Passar nos testes executados.
7. Estiver documentada no OpenAPI, quando aplicável.
8. Estiver compatível com o frontend.
9. Não violar as restrições de escopo.
10. Não introduzir problemas conhecidos de segurança ou integridade.

O backend será considerado pronto para produção quando todas as fases previstas estiverem concluídas, os critérios de aceite forem atendidos e a integração ponta a ponta estiver homologada.

---

**Fim do documento — Sabores da Terra / PLAN.md**

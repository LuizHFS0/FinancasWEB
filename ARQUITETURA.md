# FinançasWEB --- Arquitetura da Aplicação

**Versão:** 1.0 --- visão arquitetural\
**Status:** proposta para orientar a implementação da V1.

## 1. Objetivo

Definir a organização técnica do FinançasWEB, separando interface, API,
regras de negócio, persistência, arquivos privados e operações de
infraestrutura.

## 2. Tecnologias

  -----------------------------------------------------------------------
  Camada                              Tecnologia proposta
  ----------------------------------- -----------------------------------
  Linguagem backend                   Python

  Framework backend                   FastAPI

  Frontend                            HTML, CSS e JavaScript

  API                                 REST/JSON

  Banco                               SQLite

  ORM/acesso a dados                  SQLAlchemy ou SQLModel (decisão
                                      técnica na implementação)

  Migrações                           Alembic ou ferramenta equivalente

  Testes                              pytest

  Servidor                            Ubuntu Server

  Proxy reverso                       Nginx

  HTTPS                               Certificado TLS automatizado

  Arquivos                            Diretório privado fora da raiz
                                      pública

  E-mail                              SMTP/provedor transacional
                                      configurável
  -----------------------------------------------------------------------

## 3. Princípios arquiteturais

1.  Separar frontend e backend.
2.  Organizar o backend por domínio funcional.
3.  Manter regras financeiras fora dos endpoints HTTP.
4.  Acessar o banco por camada de repositórios/serviços.
5.  Usar transações SQLite para operações financeiras compostas.
6.  Garantir isolamento por `user_id` desde a V1.
7.  Não expor arquivos anexados diretamente por URL pública.
8.  Versionar o esquema do banco por migrações.
9.  Testar cálculos e invariantes financeiros.
10. Manter configurações e segredos fora do Git.

## 4. Camadas

### Frontend

Responsável por: - Renderizar telas. - Validar dados para melhorar a
experiência (sem substituir validação do servidor). - Consumir a API
REST. - Controlar tema claro/escuro. - Exibir gráficos, tabelas, filtros
e notificações.

### API / apresentação

Responsável por: - Receber requisições HTTP. - Validar payloads e
autenticação. - Aplicar autorização. - Chamar serviços de domínio. -
Converter resultados em respostas JSON.

### Serviços de domínio

Responsáveis por: - Regras de receitas e despesas. - Efetivação e
cancelamento. - Transferências atômicas. - Recorrências idempotentes. -
Cálculo de saldos e previsões. - Notificações. - Relatórios. -
Auditoria.

### Persistência

Responsável por: - Consultas e gravações SQLite. - Transações. -
Migrações. - Integridade referencial. - Livro de lançamentos de conta
(`account_entries`).

### Infraestrutura

Responsável por: - Nginx e HTTPS. - Processo da aplicação. - Agendamento
de rotinas. - Backup e restauração. - Diretório privado de documentos. -
Logs e monitoramento básico.

## 5. Fluxo de uma operação

Exemplo: registrar uma despesa paga.

1.  Frontend envia a despesa à API.
2.  API autentica o usuário e valida os dados.
3.  Serviço financeiro confirma que conta/categoria pertencem ao
    usuário.
4.  Serviço abre transação SQLite.
5.  Grava a despesa como efetivada.
6.  Grava lançamento negativo em `account_entries`.
7.  Grava evento de auditoria.
8.  Confirma a transação.
9.  API responde com o registro atualizado.
10. Frontend atualiza saldos e listas.

Se qualquer etapa crítica falhar antes do commit, toda a operação deve
ser revertida.

## 6. Estrutura de diretórios proposta

``` text
FinancasWEB/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── dependencies.py
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── router.py
│   │   │       └── endpoints/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── accounts/
│   │   │   ├── categories/
│   │   │   ├── transactions/
│   │   │   ├── transfers/
│   │   │   ├── recurrences/
│   │   │   ├── dashboard/
│   │   │   ├── reports/
│   │   │   ├── attachments/
│   │   │   ├── notifications/
│   │   │   ├── audit/
│   │   │   └── setup/
│   │   ├── database/
│   │   │   ├── session.py
│   │   │   ├── models/
│   │   │   └── migrations/
│   │   └── services/
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   ├── pages/
│   ├── components/
│   ├── css/
│   ├── js/
│   └── assets/
├── scripts/
│   ├── backup.py
│   ├── restore.py
│   └── maintenance.py
├── docs/
├── .env.example
├── .gitignore
└── README.md
```

Os diretórios `data/`, `backups/` e `uploads/` deverão ficar fora da
raiz pública e, preferencialmente, fora do repositório Git. Em produção,
caminhos reais serão definidos por configuração de ambiente.

## 7. API REST proposta

Prefixo: `/api/v1`.

Grupos iniciais: - `/auth` --- login, logout e sessão. - `/users` ---
perfil e preferências. - `/setup` --- estado e progresso do assistente
inicial. - `/institutions` --- bancos/instituições. - `/accounts` ---
contas e carteiras. - `/categories` e `/subcategories`. - `/incomes` ---
interface de receitas. - `/expenses` --- interface de despesas. -
`/transfers`. - `/recurrence-rules`. - `/dashboard`. - `/reports`. -
`/attachments`. - `/notifications`. - `/settings`. - `/health` --- saúde
técnica, sem expor informações sensíveis.

A API deverá aplicar autenticação e filtro de propriedade em todas as
rotas privadas. Endpoints de escrita devem validar valores, datas,
status e relacionamentos no backend.

## 8. Segurança

-   HTTPS no acesso externo.
-   Hash de senha apropriado para armazenamento de senhas.
-   Cookies de sessão `HttpOnly`, `Secure` e `SameSite` quando a
    estratégia for baseada em cookie.
-   Proteção CSRF compatível com a estratégia de autenticação.
-   Limitação de tentativas de login.
-   Segredos em arquivo de ambiente protegido ou mecanismo equivalente.
-   Validação de entrada e consultas parametrizadas.
-   Autorização por usuário em todas as operações.
-   Upload validado por conteúdo, extensão, MIME e tamanho.
-   Arquivos fora da pasta pública.
-   Logs sem credenciais, tokens ou conteúdo de documentos.
-   Política de atualização de dependências.

## 9. SQLite e concorrência

SQLite é adequado para a primeira versão pessoal e para carga moderada,
desde que o acesso seja disciplinado.

Recomendações: - Habilitar chaves estrangeiras em toda conexão. - Usar
modo WAL quando apropriado. - Configurar timeout de espera de
bloqueio. - Manter transações de escrita curtas. - Não manter transação
aberta durante envio de e-mail ou processamento de arquivo. - Usar
backup consistente via API/mecanismo de backup SQLite. - Monitorar
tamanho do banco e concorrência. - Avaliar PostgreSQL se a carga,
concorrência ou operação multiusuário crescerem.

## 10. Rotinas em segundo plano

Rotinas previstas: - Gerar ocorrências recorrentes. - Identificar
vencimentos e atrasos. - Criar notificações internas. - Enfileirar e
enviar e-mails. - Executar backup diário. - Aplicar retenção de
backups. - Verificar integridade e registrar resultado.

As rotinas devem ser idempotentes e protegidas contra execução
simultânea duplicada. A tecnologia de agendamento será definida na
implantação (cron/systemd timer ou scheduler integrado).

## 11. Implantação

Proposta para Ubuntu Server: - Nginx como proxy reverso. - Aplicação
FastAPI executada por Uvicorn/Gunicorn conforme configuração validada. -
Serviço `systemd` para inicialização e reinício. - HTTPS com certificado
válido. - Firewall permitindo somente portas necessárias. - SQLite,
anexos e backups em diretórios privados com permissões restritas. -
Variáveis de ambiente para caminhos, segredo de sessão e SMTP. - Logs
com rotação.

## 12. Backup e recuperação

-   Backup diário consistente do SQLite.
-   Retenção de 30 dias.
-   Backup manual.
-   Verificação de integridade.
-   Restauração documentada e testada.
-   Anexos precisam entrar na estratégia de backup junto com o banco,
    preservando consistência entre metadados e arquivos.
-   Backups ficam no próprio servidor na V1; risco de perda física
    permanece até existir cópia externa.

## 13. Testes

-   Testes unitários para regras de negócio.
-   Testes de integração com SQLite temporário.
-   Testes de API com usuário autenticado.
-   Testes de isolamento entre usuários.
-   Testes de transferências atômicas.
-   Testes de idempotência de recorrências.
-   Testes de cálculo de saldos.
-   Testes de anexos inválidos e acima de 2 MB.
-   Testes de backup e restauração.
-   Testes de relatórios e filtros.

## 14. Decisões técnicas ainda abertas

-   SQLAlchemy ou SQLModel.
-   Estratégia de sessão/autenticação.
-   Biblioteca de gráficos.
-   Biblioteca de geração PDF e Excel.
-   Provedor SMTP.
-   Agendador das rotinas.
-   Estratégia final de ledger e estornos.
-   Caminhos e política de permissões em produção.

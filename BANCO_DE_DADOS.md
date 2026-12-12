# FinançasWEB --- Modelagem do Banco de Dados SQLite

**Versão:** 1.0 --- proposta inicial\
**Objetivo:** definir uma base relacional consistente para a V1.\
**Observação:** este documento é uma proposta de modelagem. O esquema
SQL definitivo deverá ser validado e acompanhado de migrações e testes
antes da implementação.

## 1. Decisões de modelagem

-   SQLite como banco da aplicação.
-   Chaves primárias inteiras ou UUIDs; a decisão final deverá ser
    uniforme. Esta proposta usa `INTEGER PRIMARY KEY` para simplicidade
    e `user_id` em todas as entidades pertencentes ao usuário.
-   Valores monetários em centavos (`INTEGER`), nunca `REAL`/ponto
    flutuante.
-   Datas armazenadas em ISO 8601 (`YYYY-MM-DD`); timestamps em UTC ISO
    8601.
-   `PRAGMA foreign_keys = ON` em toda conexão.
-   Restrições `CHECK`, índices e chaves estrangeiras para reforçar
    integridade.
-   `created_at` e `updated_at` nas entidades mutáveis.
-   Exclusão lógica/arquivamento para entidades de referência e
    registros financeiros com histórico.
-   Migrações de esquema versionadas.

## 2. Entidades principais

### 2.1 `users`

Armazena contas de acesso.

  Campo           Tipo          Regra
  --------------- ------------- -----------------------------------
  id              INTEGER PK    Identificador
  name            TEXT          Nome de exibição
  username        TEXT UNIQUE   Login
  email           TEXT          E-mail
  password_hash   TEXT          Hash seguro, nunca senha em texto
  is_active       INTEGER       0/1
  created_at      TEXT          UTC
  updated_at      TEXT          UTC

### 2.2 `user_settings`

Preferências individuais.

  Campo        Tipo               Regra
  ------------ ------------------ -------------------
  id           INTEGER PK         
  user_id      INTEGER FK users   UNIQUE
  theme        TEXT               `light` ou `dark`
  timezone     TEXT               Fuso configurado
  currency     TEXT               Padrão `BRL`
  created_at   TEXT               
  updated_at   TEXT               

### 2.3 `institutions`

Bancos e instituições financeiras.

  Campo         Tipo               Regra
  ------------- ------------------ ---------------------
  id            INTEGER PK         
  user_id       INTEGER FK users   Proprietário
  name          TEXT               Nome da instituição
  description   TEXT NULL          Opcional
  is_active     INTEGER            0/1
  created_at    TEXT               
  updated_at    TEXT               

### 2.4 `accounts`

Contas bancárias e carteiras.

  -----------------------------------------------------------------------
  Campo                   Tipo                    Regra
  ----------------------- ----------------------- -----------------------
  id                      INTEGER PK              

  user_id                 INTEGER FK users        Proprietário

  institution_id          INTEGER FK institutions Nulo para carteira
                          NULL                    independente

  name                    TEXT                    Nome da conta/carteira

  account_type            TEXT                    Ex.: checking, savings,
                                                  cash, wallet, other

  opening_date            TEXT                    Data de abertura no
                                                  sistema

  is_active               INTEGER                 0/1

  created_at              TEXT                    

  updated_at              TEXT                    
  -----------------------------------------------------------------------

A instituição e a conta devem pertencer ao mesmo usuário. Essa regra
deve ser validada na camada de serviço e, quando viável, também por
restrições no banco.

### 2.5 `categories`

Categorias de receitas e despesas.

  Campo        Tipo               Regra
  ------------ ------------------ -----------------------
  id           INTEGER PK         
  user_id      INTEGER FK users   
  name         TEXT               
  direction    TEXT               `income` ou `expense`
  is_active    INTEGER            0/1
  created_at   TEXT               
  updated_at   TEXT               

Índice único recomendado: `(user_id, direction, name)` para categorias
ativas, conforme política de nomes.

### 2.6 `subcategories`

Subcategorias pertencentes a uma categoria.

  Campo         Tipo                    Regra
  ------------- ----------------------- -------
  id            INTEGER PK              
  user_id       INTEGER FK users        
  category_id   INTEGER FK categories   
  name          TEXT                    
  is_active     INTEGER                 0/1
  created_at    TEXT                    
  updated_at    TEXT                    

A categoria vinculada deve pertencer ao mesmo usuário e ter o mesmo tipo
de movimentação.

## 3. Movimentações financeiras

### 3.1 `transactions`

Tabela comum para receitas e despesas, apesar de a interface apresentar
módulos separados. Essa abordagem reduz duplicação e centraliza
validações.

  Campo              Tipo                               Regra
  ------------------ ---------------------------------- -------------------------------------
  id                 INTEGER PK                         
  user_id            INTEGER FK users                   Proprietário
  transaction_type   TEXT                               `income` ou `expense`
  description        TEXT                               Obrigatório
  amount_cents       INTEGER                            Maior que zero
  status             TEXT                               `pending`, `completed`, `cancelled`
  account_id         INTEGER FK accounts                Conta de entrada/saída
  category_id        INTEGER FK categories              Categoria compatível
  subcategory_id     INTEGER FK subcategories NULL      Opcional
  due_date           TEXT NULL                          Data prevista/vencimento
  effective_date     TEXT NULL                          Data efetiva
  notes              TEXT NULL                          Observações
  recurrence_id      INTEGER FK recurrence_rules NULL   Origem recorrente
  created_at         TEXT                               
  updated_at         TEXT                               
  completed_at       TEXT NULL                          Quando efetivada

**Regras importantes:** - `amount_cents > 0`. - `transaction_type`
define receita ou despesa. - `pending` não altera o saldo efetivo. -
`completed` altera o saldo da conta conforme o tipo. - Cancelamentos não
devem apagar silenciosamente o histórico. - Mudanças em registros
efetivados devem gerar auditoria e ajuste/estorno controlado. -
Categoria e subcategoria devem pertencer ao usuário e ser compatíveis
com o tipo. - Conta deve pertencer ao usuário.

### 3.2 `transfers`

Operação de transferência entre duas contas próprias.

  Campo                    Tipo                  Regra
  ------------------------ --------------------- -------------------------------------
  id                       INTEGER PK            
  user_id                  INTEGER FK users      
  source_account_id        INTEGER FK accounts   Origem
  destination_account_id   INTEGER FK accounts   Destino
  amount_cents             INTEGER               Maior que zero
  status                   TEXT                  `pending`, `completed`, `cancelled`
  transfer_date            TEXT                  Data prevista/realizada
  description              TEXT NULL             
  created_at               TEXT                  
  updated_at               TEXT                  
  completed_at             TEXT NULL             

Restrições: - Origem diferente do destino. - Ambas as contas pertencem
ao mesmo usuário. - Ao concluir, registrar débito e crédito na mesma
transação SQLite. - Não criar receita/despesa comum para representar a
transferência. - Se for necessário histórico contábil detalhado,
implementar tabela de lançamentos de conta (ledger) vinculada à
transferência.

## 4. Recorrências

### 4.1 `recurrence_rules`

  Campo              Tipo                            Regra
  ------------------ ------------------------------- ----------------------------------------
  id                 INTEGER PK                      
  user_id            INTEGER FK users                
  transaction_type   TEXT                            `income` ou `expense`
  description        TEXT                            
  amount_cents       INTEGER                         Maior que zero
  account_id         INTEGER FK accounts             
  category_id        INTEGER FK categories           
  subcategory_id     INTEGER FK subcategories NULL   
  frequency          TEXT                            `daily`, `weekly`, `monthly`, `yearly`
  interval_value     INTEGER                         Ex.: a cada 1 mês
  start_date         TEXT                            
  end_date           TEXT NULL                       
  occurrence_limit   INTEGER NULL                    
  next_run_date      TEXT                            Próxima ocorrência
  is_active          INTEGER                         0/1
  created_at         TEXT                            
  updated_at         TEXT                            

### 4.2 `recurrence_occurrences`

  Campo                Tipo                          Regra
  -------------------- ----------------------------- -------------------
  id                   INTEGER PK                    
  recurrence_rule_id   INTEGER FK recurrence_rules   
  transaction_id       INTEGER FK transactions       UNIQUE
  scheduled_date       TEXT                          
  generated_at         TEXT                          
  occurrence_key       TEXT                          Chave idempotente

Criar índice único que impeça duplicidade por regra e ocorrência. O
gerador deve ser idempotente: executar duas vezes não pode criar dois
lançamentos para a mesma ocorrência.

## 5. Abertura de saldo e ajustes

### 5.1 `balance_adjustments`

  Campo             Tipo                  Regra
  ----------------- --------------------- ------------------------------------
  id                INTEGER PK            
  user_id           INTEGER FK users      
  account_id        INTEGER FK accounts   
  adjustment_type   TEXT                  `opening` ou `correction`
  amount_cents      INTEGER               Valor assinado, conforme convenção
  adjustment_date   TEXT                  
  description       TEXT                  Motivo
  created_at        TEXT                  

O saldo inicial será um ajuste de abertura, não uma receita. Correções
posteriores deverão ser auditadas. Definir uma convenção única para o
sinal do valor e documentá-la na implementação.

## 6. Anexos

### 6.1 `attachments`

  Campo             Tipo                      Regra
  ----------------- ------------------------- -----------------------------
  id                INTEGER PK                
  user_id           INTEGER FK users          
  transaction_id    INTEGER FK transactions   
  original_name     TEXT                      Nome apresentado ao usuário
  storage_name      TEXT UNIQUE               Nome aleatório interno
  relative_path     TEXT                      Caminho privado
  mime_type         TEXT                      MIME validado
  size_bytes        INTEGER                   `1..2097152`
  checksum_sha256   TEXT                      Integridade
  created_at        TEXT                      

O arquivo fica no sistema de arquivos privado do servidor; o banco
guarda metadados e caminho relativo. Downloads passam por endpoint
autenticado. Validar assinatura real do conteúdo e não confiar apenas em
extensão/MIME informado pelo cliente.

## 7. Notificações e e-mail

### 7.1 `notification_preferences`

Preferências por usuário e tipo de evento/canal.

Campos sugeridos: - `id` - `user_id` - `event_type` - `channel`
(`in_app` ou `email`) - `is_enabled` - `days_before` (quando
aplicável) - `created_at` - `updated_at`

### 7.2 `notifications`

-   `id`
-   `user_id`
-   `event_type`
-   `title`
-   `message`
-   `related_transaction_id` opcional
-   `scheduled_for`
-   `read_at` opcional
-   `created_at`

### 7.3 `email_outbox`

Fila de e-mails para envio confiável: - `id` - `user_id` - `recipient` -
`subject` - `body_text` - `status` (`pending`, `sent`, `failed`) -
`attempt_count` - `next_attempt_at` - `sent_at` - `last_error` (sem
credenciais ou dados secretos) - `created_at`

Credenciais SMTP não devem ficar nesta tabela nem no repositório; usar
variáveis de ambiente ou arquivo de segredo protegido.

## 8. Auditoria

### 8.1 `audit_logs`

-   `id`
-   `user_id`
-   `actor_user_id`
-   `entity_type`
-   `entity_id`
-   `action`
-   `before_json` (com cuidado para não armazenar segredos)
-   `after_json`
-   `reason`
-   `created_at`

Registrar operações relevantes: criação, edição, efetivação,
cancelamento, ajuste de saldo, transferência, restauração e mudanças de
configuração.

## 9. Migrações e metadados

### 9.1 `schema_migrations`

-   `version INTEGER PRIMARY KEY`
-   `applied_at TEXT`

Toda alteração estrutural deverá ser uma migração versionada. Não
depender apenas de criar tabelas automaticamente na inicialização.

## 10. Diagrama lógico simplificado

``` mermaid
erDiagram
    USERS ||--|| USER_SETTINGS : possui
    USERS ||--o{ INSTITUTIONS : cadastra
    USERS ||--o{ ACCOUNTS : possui
    INSTITUTIONS ||--o{ ACCOUNTS : agrupa
    USERS ||--o{ CATEGORIES : define
    CATEGORIES ||--o{ SUBCATEGORIES : contem
    USERS ||--o{ TRANSACTIONS : registra
    ACCOUNTS ||--o{ TRANSACTIONS : movimenta
    CATEGORIES ||--o{ TRANSACTIONS : classifica
    USERS ||--o{ TRANSFERS : realiza
    ACCOUNTS ||--o{ TRANSFERS : origem_destino
    USERS ||--o{ RECURRENCE_RULES : define
    RECURRENCE_RULES ||--o{ RECURRENCE_OCCURRENCES : gera
    TRANSACTIONS ||--o{ ATTACHMENTS : possui
    USERS ||--o{ NOTIFICATIONS : recebe
    USERS ||--o{ AUDIT_LOGS : gera
```

## 11. Índices recomendados

-   `transactions(user_id, transaction_type, status, due_date)`
-   `transactions(user_id, effective_date)`
-   `transactions(user_id, account_id, effective_date)`
-   `transactions(user_id, category_id, effective_date)`
-   `accounts(user_id, is_active)`
-   `categories(user_id, direction, is_active)`
-   `notifications(user_id, read_at, scheduled_for)`
-   `recurrence_rules(is_active, next_run_date)`
-   `audit_logs(user_id, created_at)`

## 12. Observação importante: estratégia de saldo

Para a primeira implementação, escolher explicitamente uma fonte de
verdade para saldos. A recomendação é manter um livro de lançamentos
imutáveis (`account_entries`) para cada impacto efetivo em conta,
incluindo abertura, receita, despesa, transferência e ajuste. O saldo
será a soma dos lançamentos da conta. `transactions` e `transfers`
representam os documentos/intenções de negócio; `account_entries`
registra o impacto efetivo.

Essa camada evita depender de cálculos frágeis e facilita auditoria,
correção e reconciliação. O esquema final deverá incluir: -
`account_entries(id, user_id, account_id, source_type, source_id, amount_cents, effective_date, created_at)`. -
Índice por `(user_id, account_id, effective_date)`. - Chave idempotente
para impedir lançamento duplicado. - Transferência concluída cria duas
entradas na mesma transação de banco: uma negativa e outra positiva.

## 13. Testes obrigatórios do banco

-   Chaves estrangeiras habilitadas.
-   Não aceitar valor zero/negativo em transações comuns.
-   Não aceitar conta de outro usuário.
-   Não aceitar categoria incompatível.
-   Não aceitar transferência para a mesma conta.
-   Impedir ocorrência recorrente duplicada.
-   Garantir atomicidade da transferência.
-   Garantir que saldos iniciais não sejam receitas.
-   Garantir que cancelamento/estorno preserve histórico.

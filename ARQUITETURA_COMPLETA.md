# FinançasWEB --- Arquitetura Técnica Completa

**Versão:** 1.0 --- blueprint técnico inicial\
**Finalidade:** servir como documento central de referência para
implementar, testar, implantar e manter o FinançasWEB.

> Este documento consolida a arquitetura proposta. Não representa código
> já implementado. Pontos marcados como "a decidir" precisam ser
> confirmados antes de sua implementação.

## 1. Resumo executivo

O FinançasWEB será uma aplicação web privada de finanças pessoais, com
backend Python/FastAPI, frontend HTML/CSS/JavaScript e banco SQLite. A
primeira instalação atenderá um usuário, mas todas as entidades
financeiras terão propriedade por usuário para permitir expansão futura.

A arquitetura será modular e organizada por domínio. A camada de
interface não conterá regras financeiras críticas. Toda regra de saldo,
efetivação, transferência, recorrência, autorização e validação será
aplicada no backend.

## 2. Visão de contexto

``` mermaid
flowchart TB
    U[Usuário] -->|HTTPS| N[Nginx / Proxy reverso]
    N --> F[Frontend web]
    N --> API[FastAPI / REST]
    F -->|JSON| API
    API --> S[Serviços de domínio]
    S --> DB[(SQLite)]
    S --> FS[(Arquivos privados)]
    S --> Q[Fila de e-mail]
    Q --> SMTP[Provedor SMTP]
    JOB[Agendador de rotinas] --> S
    JOB --> BK[Backups]
    DB --> BK
```

## 3. Stack tecnológica

### Obrigatória/definida no planejamento

-   Python.
-   FastAPI.
-   HTML, CSS e JavaScript.
-   SQLite.
-   Ubuntu Server para implantação inicial.
-   Nginx e HTTPS como proposta de publicação segura.

### A decidir na implementação

-   ORM: SQLAlchemy ou SQLModel.
-   Migrações: Alembic ou alternativa.
-   Validação: Pydantic integrado ao FastAPI.
-   Hash de senha: Argon2id ou bcrypt por biblioteca mantida.
-   Sessão: cookie seguro ou tokens; preferir uma solução simples e
    segura para aplicação web própria.
-   Gráficos: biblioteca JavaScript adequada.
-   PDF e Excel: bibliotecas Python mantidas.
-   E-mail: SMTP/provedor transacional.
-   Testes: pytest e cliente de teste do FastAPI.

## 4. Arquitetura lógica em camadas

``` mermaid
flowchart TD
    UI[Frontend: páginas, componentes e estado] --> HTTP[API REST / validação HTTP]
    HTTP --> AUTH[Autenticação e autorização]
    HTTP --> APP[Serviços de aplicação]
    APP --> DOMAIN[Regras de domínio]
    DOMAIN --> REPO[Repositórios]
    REPO --> DB[(SQLite)]
    APP --> FILES[Serviço de arquivos]
    FILES --> STORAGE[(Armazenamento privado)]
    APP --> MAIL[Serviço de notificações]
    MAIL --> OUTBOX[(Fila no SQLite)]
    APP --> AUDIT[Serviço de auditoria]
```

### 4.1 Frontend

Responsabilidades: - Apresentar dashboard e módulos. - Capturar dados e
enviar à API. - Fazer validações de conveniência. - Exibir erros do
servidor. - Controlar tema claro/escuro. - Exibir notificações e
gráficos. - Não calcular nem persistir saldo como fonte de verdade.

### 4.2 API

Responsabilidades: - Receber e validar requisições. - Autenticar o
usuário. - Garantir autorização e propriedade dos recursos. - Chamar
serviços de aplicação. - Retornar respostas consistentes. - Não
concentrar regras de domínio diretamente nos endpoints.

### 4.3 Serviços de aplicação/domínio

Módulos: - Autenticação e usuários. - Instituições, contas e
carteiras. - Categorias e subcategorias. - Receitas e despesas. - Livro
de lançamentos e saldos. - Transferências. - Recorrências. - Dashboard e
previsões. - Relatórios. - Documentos. - Notificações e e-mail. -
Auditoria. - Configuração inicial. - Backup e manutenção.

### 4.4 Persistência

-   Repositórios encapsulam consultas.
-   Transações de banco são explícitas.
-   Chaves estrangeiras habilitadas.
-   Migrações versionadas.
-   Valores monetários em centavos inteiros.
-   Todas as consultas de dados privados filtram por `user_id`.

## 5. Estrutura de código proposta

``` text
FinancasWEB/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   ├── logging.py
│   │   │   └── dependencies.py
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── router.py
│   │   │       └── endpoints/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── setup/
│   │   │   ├── institutions/
│   │   │   ├── accounts/
│   │   │   ├── categories/
│   │   │   ├── transactions/
│   │   │   ├── ledger/
│   │   │   ├── transfers/
│   │   │   ├── recurrences/
│   │   │   ├── dashboard/
│   │   │   ├── reports/
│   │   │   ├── attachments/
│   │   │   ├── notifications/
│   │   │   ├── audit/
│   │   │   └── backups/
│   │   ├── database/
│   │   │   ├── session.py
│   │   │   ├── models/
│   │   │   └── migrations/
│   │   └── shared/
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   ├── pages/
│   ├── components/
│   ├── css/
│   ├── js/
│   └── assets/
├── scripts/
├── docs/
├── .env.example
├── .gitignore
└── README.md
```

### Convenção de módulo

Cada módulo deve manter, quando necessário: - `router.py`: endpoints. -
`schemas.py`: entrada/saída. - `models.py`: modelos de persistência. -
`service.py`: regras de negócio. - `repository.py`: consultas. -
`tests/`: testes do domínio.

Não é obrigatório criar todos os arquivos em módulos pequenos; evitar
fragmentação artificial.

## 6. Modelo financeiro: livro de lançamentos

### 6.1 Princípio

O saldo de uma conta não deve ser atualizado por alterações isoladas em
um campo `balance`. A fonte de verdade recomendada é um livro de
lançamentos (`account_entries`).

Cada evento financeiro efetivo cria uma ou mais entradas: - Abertura de
saldo: entrada positiva ou negativa de abertura. - Receita realizada:
entrada positiva. - Despesa paga: entrada negativa. - Transferência:
saída negativa na origem e entrada positiva no destino. - Correção:
entrada de ajuste identificada e auditada.

Saldo da conta = soma das entradas efetivas da conta até a data de
referência.

### 6.2 Imutabilidade e correções

Entradas do livro não devem ser editadas silenciosamente. Correções
devem criar estorno/lançamento compensatório, preservando histórico e
auditoria.

### 6.3 Atomicidade

A conclusão de uma transferência grava a operação e suas duas entradas
em uma única transação SQLite. Se qualquer gravação falhar, nenhuma
parte fica persistida.

### 6.4 Idempotência

Cada efeito financeiro precisa de uma chave de origem única. Isso impede
que uma repetição de requisição, tarefa ou rotina gere impacto
duplicado.

## 7. Estados e ciclo de vida

### Receitas e despesas

Estados propostos: - `pending`: prevista, sem impacto no saldo
efetivo. - `completed`: recebida/paga, com impacto no livro. -
`cancelled`: cancelada, sem impacto novo.

Uma movimentação efetivada não deve voltar a pendente por simples
edição. A reversão deve ser uma operação explícita, auditada e com
lançamento compensatório.

### Transferências

-   `pending`: prevista.
-   `completed`: débito e crédito registrados atomicamente.
-   `cancelled`: cancelada sem impacto efetivo.

### Recorrências

Uma regra ativa gera ocorrências pendentes. A efetivação continua
manual. O mecanismo de geração deve registrar cada ocorrência e não
repetir uma ocorrência já criada.

## 8. Previsões e saldos

Separar claramente: - **Saldo atual:** soma dos lançamentos efetivos até
agora. - **Saldo previsto:** saldo atual mais efeitos futuros estimados
de receitas/despesas pendentes até uma data. - **Patrimônio
financeiro:** soma dos saldos atuais de contas/carteiras incluídas. -
**Resultado do período:** receitas efetivadas menos despesas efetivadas
no intervalo.

Transferências não alteram o patrimônio consolidado. Ajustes de abertura
não são receita. Relatórios devem indicar se mostram valores previstos
ou realizados.

A regra exata de previsão (data de corte, pendências vencidas,
transferências futuras) deverá ser implementada e testada de forma
uniforme.

## 9. Contratos de API sugeridos

Prefixo: `/api/v1`.

  Método      Rota                               Finalidade
  ----------- ---------------------------------- ------------------------------------
  POST        `/auth/login`                      Autenticar
  POST        `/auth/logout`                     Encerrar sessão
  GET         `/auth/me`                         Usuário atual
  GET/PATCH   `/users/me`                        Perfil
  GET/PATCH   `/users/me/settings`               Preferências
  GET/POST    `/institutions`                    Listar/criar instituições
  GET/POST    `/accounts`                        Listar/criar contas
  PATCH       `/accounts/{id}`                   Editar conta
  GET/POST    `/categories`                      Categorias
  GET/POST    `/categories/{id}/subcategories`   Subcategorias
  GET/POST    `/incomes`                         Receitas
  GET/POST    `/expenses`                        Despesas
  GET/PATCH   `/transactions/{id}`               Consultar/editar movimentação
  POST        `/transactions/{id}/complete`      Efetivar
  POST        `/transactions/{id}/cancel`        Cancelar
  GET/POST    `/transfers`                       Transferências
  POST        `/transfers/{id}/complete`         Efetivar transferência
  GET/POST    `/recurrence-rules`                Regras recorrentes
  PATCH       `/recurrence-rules/{id}`           Editar regra
  GET         `/dashboard/summary`               Resumo
  GET         `/dashboard/cashflow`              Fluxo
  GET         `/reports/...`                     Relatórios
  POST        `/transactions/{id}/attachments`   Enviar anexo
  GET         `/attachments/{id}`                Baixar/visualizar anexo autorizado
  GET         `/notifications`                   Listar notificações
  PATCH       `/notifications/{id}/read`         Marcar como lida
  GET/PATCH   `/notification-preferences`        Preferências
  GET         `/setup/status`                    Estado do assistente
  PATCH       `/setup/progress`                  Salvar progresso

Os endpoints são uma proposta de contrato, não implementação final. Toda
rota deve validar propriedade do usuário. Paginação e filtros devem ser
padronizados.

## 10. Segurança detalhada

### Autenticação

-   Hash de senha com Argon2id ou bcrypt por biblioteca atualizada.
-   Nunca registrar senha em logs.
-   Respostas de login não devem revelar se usuário ou senha estavam
    incorretos.
-   Limitar tentativas e aplicar atraso/bloqueio temporário.
-   Sessão com expiração e encerramento.
-   Cookies `HttpOnly`, `Secure`, `SameSite` se cookies forem
    utilizados.
-   Proteção CSRF se autenticação baseada em cookie.
-   Segredo de sessão forte e fora do repositório.

### Autorização

-   `user_id` derivado da identidade autenticada, não confiado do corpo
    da requisição.
-   Consultas sempre escopadas pelo usuário.
-   IDs de outro usuário devem retornar resposta que não revele a
    existência do recurso.
-   Testes específicos de isolamento multiusuário.

### Uploads

-   Aceitar apenas PDF/JPG/JPEG/PNG.
-   Limite estrito de 2 MiB (2.097.152 bytes) por arquivo; confirmar se
    "2 MB" comercial será tratado como 2.000.000 bytes ou 2 MiB antes da
    implementação.
-   Conferir extensão, MIME e assinatura.
-   Nome interno aleatório.
-   Armazenar fora da raiz pública.
-   Download por endpoint autenticado.
-   Não executar nem interpretar arquivos enviados no servidor.
-   Considerar varredura antimalware se a exposição e o ambiente
    justificarem.

### Operação

-   HTTPS.
-   Firewall restritivo.
-   Atualizações de segurança.
-   Permissões mínimas para arquivos e serviço.
-   Segredos em arquivo de ambiente com permissões restritas.
-   Logs com rotação e sem dados sensíveis.

## 11. Rotinas e agendamento

Rotinas: 1. Gerar ocorrências recorrentes. 2. Verificar vencimentos. 3.
Criar notificações internas. 4. Enfileirar e enviar e-mails. 5. Executar
backup diário. 6. Aplicar retenção de 30 dias. 7. Verificar integridade
do banco e dos backups.

Cada rotina deve: - Poder ser executada novamente sem duplicar
resultados. - Registrar início, fim, resultado e erro. - Usar
bloqueio/controle para impedir execuções concorrentes incompatíveis. -
Não manter transações SQLite abertas durante operações lentas externas.

A implementação inicial pode usar `systemd timer` ou `cron`; a escolha
deve ser única e documentada.

## 12. E-mail

-   Configuração de host, porta, usuário, senha e remetente por
    ambiente.
-   Não guardar credenciais SMTP no banco ou Git.
-   Fila de saída persistida.
-   Tentativas com espera progressiva.
-   Marcar falhas sem perder a notificação interna.
-   Evitar enviar mensagens duplicadas.
-   Permitir testar configuração de e-mail nas configurações.

## 13. Arquivos e armazenamento

Separar diretórios: - Banco de dados ativo. - Documentos anexados. -
Backups. - Logs.

Todos devem estar fora da raiz pública e com permissões mínimas. O
backup deve incluir banco e anexos, de forma consistente. Definir
política para arquivos órfãos e remoção de anexos.

## 14. Implantação no Ubuntu Server

Fluxo proposto: 1. Criar usuário de sistema dedicado. 2. Criar
diretórios de dados, anexos, backups e logs. 3. Configurar ambiente
Python virtual. 4. Instalar dependências travadas por versão. 5. Aplicar
migrações. 6. Configurar variáveis de ambiente. 7. Criar serviço systemd
para FastAPI. 8. Configurar Nginx como proxy reverso. 9. Configurar
HTTPS. 10. Ajustar firewall. 11. Executar testes de saúde e login. 12.
Testar backup e restauração antes de considerar a instalação pronta.

A aplicação não deverá executar como root. O processo deve ter acesso
somente aos diretórios necessários.

## 15. Backup, restauração e continuidade

-   Backup diário consistente do SQLite usando API de backup ou
    procedimento seguro.
-   Backup conjunto dos anexos.
-   Retenção de 30 dias.
-   Backup manual sob demanda.
-   Verificação `PRAGMA integrity_check` em cópia de verificação.
-   Restauração em procedimento controlado, com parada de escrita e
    validação.
-   Registrar resultado da operação.
-   Testar restauração periodicamente.

Risco conhecido: backups no mesmo servidor não protegem contra falha
física, roubo, incêndio ou comprometimento integral da máquina. Backup
externo fica como evolução futura.

## 16. Observabilidade e manutenção

-   Logs estruturados para aplicação e rotinas.
-   Identificador de requisição para diagnóstico.
-   Endpoint de saúde sem expor segredos.
-   Monitorar espaço em disco, tamanho do SQLite e diretório de anexos.
-   Registrar falhas de envio de e-mail e backup.
-   Atualizar dependências de forma controlada.
-   Manter changelog e migrações.

## 17. Estratégia de testes

### Unitários

-   Cálculo de saldo.
-   Cálculo de previsão.
-   Validação de categoria.
-   Regra de recorrência.
-   Conversão de moeda para centavos.
-   Datas e vencimentos.

### Integração

-   Receita efetivada.
-   Despesa efetivada.
-   Transferência atômica.
-   Ajuste de abertura.
-   Cancelamento e estorno.
-   Geração recorrente idempotente.
-   Anexos e autorização.
-   Notificações e fila de e-mail.

### Segurança

-   Acesso sem login.
-   Tentativa de acessar ID de outro usuário.
-   Upload de arquivo não permitido.
-   Upload acima do limite.
-   Tentativa de falsificar MIME.
-   Proteção de sessão e CSRF conforme estratégia.

### Operação

-   Migração de banco.
-   Backup e restauração.
-   Reinício do serviço.
-   Falha e repetição de rotina.
-   Recuperação após interrupção.

## 18. Plano de implementação por fases

### Fase 0 --- Fundação

-   Repositório e estrutura.
-   Configuração.
-   SQLite, ORM e migrações.
-   Testes e logging.

### Fase 1 --- Acesso e configuração

-   Usuário inicial.
-   Login e sessão.
-   Preferências.
-   Assistente inicial.
-   Isolamento por usuário.

### Fase 2 --- Cadastros financeiros

-   Instituições.
-   Contas e carteiras.
-   Categorias e subcategorias.
-   Saldos de abertura.

### Fase 3 --- Núcleo financeiro

-   Livro de lançamentos.
-   Receitas.
-   Despesas.
-   Efetivação, cancelamento e estorno.
-   Transferências.

### Fase 4 --- Planejamento

-   Contas a pagar/receber.
-   Recorrências.
-   Previsões e alertas de vencimento.

### Fase 5 --- Visão e relatórios

-   Dashboard.
-   Gráficos.
-   Relatórios e filtros.
-   Exportação PDF/Excel.

### Fase 6 --- Documentos e notificações

-   Upload privado.
-   Notificações internas.
-   Configuração SMTP e e-mails.

### Fase 7 --- Operação e publicação

-   Backup/restore.
-   Nginx, HTTPS e systemd.
-   Hardening.
-   Testes de aceitação e documentação de operação.

## 19. Decisões pendentes que bloqueiam detalhes de implementação

1.  Definir pagamentos/recebimentos parciais.
2.  Definir política de estorno e edição após efetivação.
3.  Definir tratamento de tarifas em transferências.
4.  Definir efeito de editar recorrência sobre ocorrências já geradas.
5.  Definir se categorias padrão serão pré-cadastradas.
6.  Definir limite de quantidade de anexos por movimentação.
7.  Definir se limite de 2 MB significa 2.000.000 bytes ou 2 MiB.
8.  Definir provedor SMTP.
9.  Definir estratégia de recuperação de senha.
10. Definir fuso horário padrão.
11. Definir formato e escopo dos relatórios exportados.
12. Definir política de retenção de auditoria.

## 20. Critério de pronto para iniciar a codificação

A codificação pode começar após: - Aprovar esta arquitetura. - Aprovar o
esquema relacional e o ledger. - Fechar as regras pendentes que afetam
integridade financeira. - Escolher bibliotecas e estratégia de
autenticação. - Definir o ambiente de desenvolvimento e implantação. -
Criar testes de aceitação para operações financeiras fundamentais.

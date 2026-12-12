# FinançasWEB --- Documento de Requisitos

**Projeto:** FinançasWEB\
**Documento:** Requisitos funcionais e não funcionais\
**Versão do documento:** 1.0\
**Status:** Planejamento funcional consolidado; regras técnicas
detalhadas ainda serão validadas.

## 1. Visão geral

O FinançasWEB é um sistema web privado para gerenciamento financeiro
pessoal. Seu objetivo é permitir registrar e acompanhar receitas,
despesas, transferências, saldos de contas e compromissos futuros, com
relatórios e documentos comprobatórios.

A primeira versão será utilizada por uma pessoa, mas a arquitetura
deverá permitir a inclusão de múltiplos usuários no futuro, mantendo os
dados de cada usuário isolados.

## 2. Decisões já estabelecidas

  -----------------------------------------------------------------------
  Item                                Decisão
  ----------------------------------- -----------------------------------
  Plataforma                          Aplicação web

  Banco de dados                      SQLite

  Backend                             Python com FastAPI (proposta
                                      aprovada no planejamento)

  Frontend                            HTML, CSS e JavaScript

  Organização                         Backend e frontend separados,
                                      estrutura modular

  Acesso                              Privado pela internet, com HTTPS

  Usuários                            Um usuário inicialmente;
                                      arquitetura preparada para
                                      múltiplos

  Interface                           Temas claro e escuro, com tons
                                      azuis

  Nome                                FinançasWEB (provisório)

  Registro financeiro                 Manual, com suporte a recorrências
                                      automáticas

  Anexos                              PDF, JPG, JPEG e PNG; máximo de 2
                                      MB por arquivo

  Backup                              Diário no próprio servidor
                                      inicialmente; retenção de 30 dias

  Cartões de crédito                  Fora da V1

  Investimentos                       Planejados para versão futura
  -----------------------------------------------------------------------

## 3. Escopo funcional da V1

### 3.1 Autenticação e usuários

-   Disponibilizar tela de login.
-   Armazenar senhas usando algoritmo de hash apropriado para senhas.
-   Proteger páginas e endpoints que exigem autenticação.
-   Manter sessões autenticadas de forma segura.
-   Associar os registros financeiros a um usuário, mesmo que
    inicialmente exista apenas um.
-   Preparar o modelo de dados para múltiplos usuários e isolamento
    entre eles.
-   Prever fluxo seguro de recuperação de acesso; o método de
    recuperação deverá ser definido na especificação técnica.

### 3.2 Assistente de configuração inicial

No primeiro acesso, apresentar um assistente guiado para:

1.  Criar/configurar o usuário inicial.
2.  Cadastrar bancos e carteiras.
3.  Cadastrar contas financeiras.
4.  Informar saldos iniciais.
5.  Configurar categorias e subcategorias.
6.  Configurar notificações e e-mail.
7.  Revisar os dados e concluir.

O assistente deverá salvar o progresso para permitir continuar
posteriormente.

### 3.3 Bancos, contas e carteiras

-   Cadastrar instituições financeiras (por exemplo, bancos).
-   Cadastrar uma ou mais contas vinculadas a uma instituição.
-   Cadastrar carteiras independentes, como dinheiro físico.
-   Consultar o saldo individual de cada conta/carteira.
-   Ativar, arquivar ou desativar contas sem apagar o histórico.
-   Informar saldo inicial na configuração ou no cadastro.

A estrutura deve distinguir instituição, conta financeira e carteira
independente.

### 3.4 Saldos iniciais e ajustes

-   Registrar o saldo existente na data de início do uso.
-   Registrar saldos iniciais como abertura/ajuste, nunca como receita
    ou despesa comum.
-   Incluir o saldo inicial no saldo da conta e no patrimônio
    financeiro.
-   Não incluir o saldo inicial nos totais de receitas ou despesas do
    período.
-   Registrar auditoria de ajustes posteriores, com motivo e data.

### 3.5 Receitas

-   Disponibilizar módulo próprio para receitas.
-   Cadastrar descrição, valor, data prevista ou efetiva, conta de
    destino, categoria, subcategoria e observações.
-   Permitir status pendente e realizada.
-   Permitir consultar, editar e cancelar registros, respeitando o
    histórico e a auditoria.
-   Permitir anexar comprovantes aceitos pela política de documentos.
-   Diferenciar data prevista de data efetiva quando aplicável.

### 3.6 Despesas

-   Disponibilizar módulo próprio para despesas.
-   Cadastrar descrição, valor, data prevista ou efetiva, conta de
    origem, categoria, subcategoria e observações.
-   Permitir status pendente e realizada.
-   Permitir consultar, editar e cancelar registros, respeitando o
    histórico e a auditoria.
-   Permitir anexar comprovantes aceitos pela política de documentos.
-   Diferenciar data prevista de data efetiva quando aplicável.

### 3.7 Categorias e subcategorias

-   Manter categorias e subcategorias para receitas e despesas.
-   Permitir personalização pelo usuário.
-   Impedir associações inválidas entre subcategoria e categoria.
-   Preservar categorias já utilizadas no histórico; quando não puderem
    ser excluídas, permitir desativação.
-   Definir se categorias serão compartilhadas ou separadas entre
    receitas e despesas durante a modelagem detalhada.

### 3.8 Contas a pagar e a receber

-   Exibir receitas e despesas pendentes.
-   Exibir itens próximos do vencimento e atrasados.
-   Permitir marcar uma receita como recebida e uma despesa como paga.
-   Atualizar os saldos somente conforme as regras de efetivação.
-   Permitir registrar a data efetiva diferente da data prevista.
-   O sistema não deverá marcar automaticamente uma conta como paga
    apenas porque chegou o vencimento.

Pagamentos parciais e recebimentos parciais ainda precisam de decisão
explícita antes da implementação.

### 3.9 Recorrências automáticas

-   Permitir criar regras recorrentes para receitas e despesas.
-   Frequências previstas: diária, semanal, mensal e anual.
-   Configurar início, término opcional e/ou quantidade de ocorrências.
-   Permitir pausar, retomar, editar e cancelar uma recorrência.
-   Gerar lançamentos futuros com status pendente.
-   Não marcar lançamentos gerados como pagos/recebidos automaticamente.
-   Evitar geração duplicada da mesma ocorrência.
-   Registrar a regra de origem de cada lançamento gerado.

A política de alteração de uma recorrência já existente (somente
próximas ocorrências ou também pendências já geradas) deverá ser
especificada antes do desenvolvimento.

### 3.10 Transferências

-   Disponibilizar operação própria de transferência entre
    contas/carteiras do mesmo usuário.
-   Informar origem, destino, valor, data e descrição opcional.
-   Gerar os dois lados da transferência de forma atômica: débito na
    origem e crédito no destino.
-   Não classificar transferências como receita ou despesa.
-   Não alterar o patrimônio total, desconsiderando tarifas ou
    diferenças explicitamente modeladas.
-   Impedir transferência para a mesma conta.
-   Validar valor positivo e contas pertencentes ao usuário.
-   Definir na especificação técnica como tratar transferências
    pendentes e tarifas, caso sejam necessárias.

### 3.11 Dashboard

O Dashboard deverá apresentar, com filtros de período:

-   Saldo total consolidado.
-   Receitas do período.
-   Despesas do período.
-   Saldo previsto.
-   Gráficos de receitas versus despesas.
-   Distribuição de despesas por categoria/subcategoria.
-   Próximos vencimentos.
-   Contas atrasadas.
-   Movimentações recentes.
-   Previsões financeiras.
-   Saldos por banco, conta e carteira.
-   Atalhos para cadastrar receitas, despesas e transferências.

Os valores exibidos deverão ser calculados a partir dos registros reais.
Dados fictícios poderão ser usados apenas em protótipos.

### 3.12 Relatórios

-   Resumo de receitas, despesas e resultado.
-   Relatórios mensais e comparação entre meses.
-   Despesas por categoria e subcategoria.
-   Saldos por conta/carteira.
-   Evolução do patrimônio financeiro.
-   Movimentações previstas e realizadas.
-   Filtros por período, conta, categoria, subcategoria e situação.
-   Exportação para PDF e Excel.

As regras de inclusão de pendências, transferências e ajustes de
abertura em cada relatório devem ser documentadas e consistentes.

### 3.13 Documentos e anexos

Formatos aceitos: - PDF - JPG - JPEG - PNG

Limite máximo: **2 MB por arquivo**.

Requisitos de segurança: - Validar tamanho no frontend e
obrigatoriamente no backend. - Validar extensão, MIME type e
assinatura/conteúdo do arquivo; não confiar somente no nome. - Gerar
nome interno aleatório. - Armazenar fora da pasta pública do site. -
Exigir autenticação e autorização para visualizar ou baixar. - Impedir
execução de arquivos enviados. - Limitar o número de anexos por
operação, conforme decisão técnica futura. - Definir política de remoção
e retenção de anexos.

### 3.14 Notificações

Canais: - Notificações internas no sistema. - E-mail.

Eventos previstos: - Despesa próxima do vencimento. - Despesa
atrasada. - Receita prevista. - Geração de movimentação recorrente. -
Saldo abaixo de limite configurado.

O usuário poderá: - Ativar/desativar tipos de notificação. - Configurar
antecedência dos avisos de vencimento. - Configurar separadamente
notificações internas e por e-mail. - Consultar histórico e marcar
notificações como lidas.

Os intervalos de antecedência serão personalizáveis. A integração de
e-mail exige configuração de provedor/SMTP, credenciais protegidas e
endereço de destino.

### 3.15 Backup e restauração

-   Criar backup automático diário.
-   Manter os últimos 30 dias de backups, conforme política de retenção.
-   Permitir backup manual.
-   Permitir restauração de backup por procedimento administrativo
    seguro.
-   Armazenar backups no próprio servidor na V1, em diretório separado
    do banco ativo.
-   Utilizar mecanismo consistente de backup do SQLite, evitando cópia
    insegura enquanto o banco estiver em uso.
-   Registrar data, resultado e falhas das operações.
-   Verificar integridade do backup antes de considerá-lo válido.

Backup somente no mesmo servidor não protege contra perda física do
servidor; cópia externa poderá ser adicionada futuramente.

### 3.16 Configurações e aparência

-   Alternar entre tema claro e escuro.
-   Utilizar paleta predominantemente azul.
-   Salvar preferência de tema por usuário.
-   Configurar e-mail e notificações.
-   Consultar informações da aplicação e preferências pessoais.

## 4. Fora do escopo da V1

-   Gerenciamento de cartões de crédito e faturas.
-   Controle de investimentos.
-   Integração automática com bancos.
-   Aplicativo mobile nativo.
-   Backup em nuvem ou serviço externo.
-   Uso multiusuário efetivo na primeira entrega (a arquitetura apenas
    ficará preparada).

## 5. Requisitos não funcionais

### Segurança

-   HTTPS obrigatório em acesso pela internet.
-   Hash de senha com algoritmo próprio para senhas.
-   Proteção contra CSRF quando aplicável ao modelo de sessão.
-   Validação de entrada no backend.
-   Consultas parametrizadas/ORM.
-   Controle de acesso por usuário em todas as consultas e operações.
-   Segredos fora do código-fonte.
-   Limitação de tentativas de login e proteção contra abuso.
-   Logs sem senhas, tokens ou dados sensíveis desnecessários.

### Integridade financeira

-   Valores monetários armazenados em centavos como inteiro
    (recomendação).
-   Transações atômicas para operações que alteram mais de um registro.
-   Regras claras para datas previstas e efetivas.
-   Nenhuma transferência deve ser somada como receita ou despesa.
-   Histórico de auditoria para ações financeiras relevantes.

### Usabilidade

-   Interface responsiva para desktop e celular.
-   Formulários com validação e mensagens claras.
-   Navegação consistente entre módulos.
-   Confirmação para operações destrutivas.
-   Acessibilidade básica: contraste, foco visível e rótulos.

### Manutenibilidade

-   Código modular.
-   Migrações versionadas do banco.
-   Testes automatizados para regras financeiras.
-   Documentação de instalação, configuração, backup e restauração.

## 6. Regras de negócio que precisam ser fechadas na especificação técnica

1.  Política de pagamentos/recebimentos parciais.
2.  Se uma movimentação pode ser editada após efetivada e como corrigir
    o saldo.
3.  Política para exclusão: exclusão lógica, cancelamento ou estorno.
4.  Como tratar transferências pendentes e tarifas.
5.  Como alterações de recorrência afetam ocorrências já geradas.
6.  Fuso horário e tratamento de datas.
7.  Como calcular saldo previsto e quais pendências entram na projeção.
8.  Limite de anexos por movimentação e tamanho total de armazenamento.
9.  Provedor de e-mail e forma de configuração.
10. Política de recuperação de senha para o usuário inicial.

## 7. Critérios gerais de aceite da V1

A V1 será considerada funcional quando: - O usuário conseguir configurar
sua conta e cadastrar contas financeiras. - Saldos iniciais não forem
somados às receitas. - Receitas e despesas puderem ser registradas como
pendentes e realizadas. - Transferências alterarem corretamente as
contas sem afetar receitas/despesas. - Recorrências gerarem pendências
sem duplicidade. - Dashboard e relatórios refletirem os dados reais. -
Anexos respeitarem formato e limite de 2 MB. - Notificações internas e
e-mail funcionarem conforme configuração. - Backup e restauração forem
testados. - Dados de usuários diferentes permanecerem isolados. - Testes
automatizados cobrirem os cálculos e operações financeiras críticas.

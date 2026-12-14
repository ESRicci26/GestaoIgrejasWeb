# Gestão de Igrejas Web

Sistema web para **gestão completa de igrejas**: secretaria (membros, famílias, visitantes), células e ministérios, ensino (EBD e cursos), organização (eventos, escalas, reservas, check-in), financeiro (dízimos, ofertas, contas, lançamentos), patrimônio e controle (usuários, auditoria). Inclui um **processo de pagamento simulado** (PIX, débito, crédito, dinheiro, boleto etc.).

Inspirado nos processos de administração de uma igreja **Secretaria, Células, Ensino, Financeiro, Organização, Controle, Patrimônio e Aplicativo**, além de recursos como *autocadastro de visitantes*, multi-filiais e permissões de acesso.

| Item | Valor |
|---|---|
| Pasta do projeto | `GestaoIgrejasWeb` |
| Pacote base | `br.com.javaricci` |
| Banco de dados | PostgreSQL – `gestaoigrejasweb` |
| Linguagem / build | Java 21 · Maven · Spring Boot 3.3.5 |
| Persistência | `JdbcTemplate` (sem JPA/Hibernate) |
| Frontend | Thymeleaf + Bootstrap 5 (layout responsivo) |
| Lombok | **Não utilizado** (getters/setters escritos manualmente) |
| Idioma | Todo o código, banco e telas em **português** |

> **Aviso:** todos os dados (nomes, CPFs, CNPJs, telefones, e-mails) são **fictícios**. O pagamento é **100% simulado**: nenhuma cobrança real é feita e dados de cartão nunca são gravados.

---

## 1. Como executar

### Pré-requisitos
- JDK 21 e Maven 3.9+
- PostgreSQL 14+ (ou Docker)
- Acesso à internet no navegador (Bootstrap, ícones e Chart.js são carregados por CDN)

### Passo 1 – Banco de dados
**Opção A – Docker (mais simples):**
```bash
docker compose up -d
```
O compose executa automaticamente os três scripts da pasta `banco/`.

**Opção B – PostgreSQL local (psql):**
```bash
psql -U postgres -f banco/01_criar_banco.sql
psql -U postgres -f banco/02_criar_tabelas.sql
psql -U postgres -f banco/03_popular_dados.sql
```
Os scripts 02 e 03 usam o comando `\connect gestaoigrejasweb`, portanto devem ser executados com o `psql` (no pgAdmin, conecte-se ao banco `gestaoigrejasweb` e execute o conteúdo, ignorando a linha `\connect`).

**Se utilizar o DUMP que está na pasta banco "gestaoigrejasweb.sql" não precisa executar os script acima, exceto a criação do database.**

### Passo 2 – Configuração
`src/main/resources/application.properties` usa, por padrão, `localhost:5432`, usuário `postgres` e senha `postgres`. Para alterar, defina variáveis de ambiente: `BD_URL`, `BD_USUARIO`, `BD_SENHA`.

### Passo 3 – Executar
```bash
mvn spring-boot:run
```
Acesse **http://localhost:8080** e entre com:

| E-mail | Senha |
|---|---|
| `admin@gestaoigrejas.com.br` | `igreja123` |

(Os 10 usuários de exemplo usam a mesma senha. Veja a tela *Controle → Usuários*.)

Testes unitários: `mvn test`. Pacote executável: `mvn clean package` → `java -jar target/gestao-igrejas-web-1.0.0.jar`.

---

## 2. Arquitetura (Clean Architecture / Hexagonal)

As dependências apontam **sempre para dentro**: apresentação → aplicação → domínio. A infraestrutura implementa as portas definidas pelo domínio.

```
br.com.javaricci
├── GestaoIgrejasWebAplicacao        (ponto de entrada)
├── dominio                          ← núcleo: regras e contratos (sem JDBC e sem Web)
│   ├── modelo                       entidades, ItemDominio, CatalogoDominios, CodigosDominio
│   ├── repositorio                  PORTAS de saída (interfaces Repositorio<T>, consultas)
│   ├── evento                       eventos de domínio e porta PublicadorEventos
│   ├── excecao                      RegraNegocioExcecao
│   └── pagamento                    Strategy, Factory, Builder, cadeia de validação
├── aplicacao                        ← casos de uso
│   ├── servico                      ServicoCrudPadrao (Template Method) e serviços por entidade
│   └── ouvinte                      Observers (auditoria e lançamento financeiro)
├── infraestrutura                   ← adaptadores
│   ├── persistencia                 Repositórios JDBC (JdbcTemplate) e consultas
│   ├── eventos                      adaptador do barramento de eventos
│   ├── seguranca                    sessão, contexto do usuário, interceptador
│   └── configuracao                 Web MVC e binding de formulários
└── apresentacao                     ← adaptadores de entrada (Web MVC / Thymeleaf)
    ├── controlador                  um controlador por tela
    └── visao                        FormatadorVisao (datas, moeda)
```

Estrutura de recursos: `templates/` (Thymeleaf, uma pasta por tela, `fragmentos/layout.html` e `fragmentos/menu.html`), `static/css`, `static/js`.

### Princípios SOLID aplicados
- **S** – cada classe tem uma responsabilidade (repositório persiste, serviço aplica regras, controlador trata HTTP).
- **O** – nova forma de pagamento = nova classe `@Component` implementando `EstrategiaPagamento`; nada existente é alterado.
- **L** – todos os repositórios e estratégias são substituíveis por suas abstrações.
- **I** – interfaces pequenas e específicas (`ConsultaOpcoes`, `PainelConsulta`, `ProvedorUsuarioAtual`, `PublicadorEventos`).
- **D** – serviços dependem de **portas** (interfaces); os adaptadores JDBC são injetados pelo Spring.

### Padrões de Projeto utilizados
| Padrão | Onde |
|---|---|
| **Strategy** | `EstrategiaPagamento` e suas 10 implementações (PIX, débito, crédito, dinheiro, boleto, transferência, cheque, carteira digital, depósito, débito automático) |
| **Factory** | `FabricaEstrategiaPagamento` localiza a estratégia pelo código da forma de pagamento |
| **Builder** | `ResultadoPagamento.Construtor` |
| **Template Method** | `ServicoCrudPadrao`, `EstrategiaPagamentoBase`, `EstrategiaCartaoBase`, `RepositorioJdbcBase` |
| **Chain of Responsibility** | `ElementoValidacaoPagamento` → valor → parcelas → dados do cartão |
| **Observer / Domain Events** | `PagamentoAprovadoEvento`, `PagamentoEstornadoEvento`, `OperacaoRealizadaEvento` e seus ouvintes |
| **Repository** | `Repositorio<T>` + adaptadores `*RepositorioJdbc` |
| **Ports & Adapters (Hexagonal)** | portas em `dominio.repositorio`/`dominio.evento`, adaptadores em `infraestrutura` |
| **Facade** | `ProcessamentoPagamentoServico`, `OpcoesServico` |
| **Adapter** | `PublicadorEventosSpring`, `OpcoesConsultaJdbc` |
| **Layer Supertype** | `RepositorioJdbcBase` |
| **Dependency Injection / Singleton** | beans gerenciados pelo Spring |
| **MVC / Front Controller** | Spring MVC + Thymeleaf |
| **Interceptor** | `InterceptadorAutenticacao` |

### Operações separadas de CRUD
Cada repositório expõe métodos **distintos**: `inserir`, `atualizar`, `excluir`, `listar` (e `buscarPorId`). Os controladores também separam `POST /novo` (inserir), `POST /{id}/editar` (atualizar), `POST /{id}/excluir` (excluir) e `GET /` (listar).

### Tabelas no lugar de enums
Nenhuma `enum` é usada. Valores como estado civil, formas de pagamento, status de pagamento, cargos, perfis e tipos de evento ficam em **20 tabelas de domínio** (`id`, `codigo`, `descricao`, `ativo`), editáveis em *Controle → Tabelas de Domínio*. As regras de negócio referenciam apenas o **código** estável (ex.: `APROVADO`, `PIX`), centralizado em `CodigosDominio`.

---

## 3. Funcionalidades por módulo

| Módulo | Telas |
|---|---|
| **Painel** | indicadores (membros, visitantes, grupos, receitas, despesas, saldo, pagamentos em aberto), gráfico de 6 meses, aniversariantes, próximos eventos, últimos pagamentos |
| **Secretaria** | Igrejas (sede/filiais), Famílias, Membros, Visitantes, Atendimentos Pastorais, Pedidos de Oração, Autocadastro público |
| **Células e Ministérios** | Grupos/Células, Participantes, Ministérios, Voluntários |
| **Ensino** | Cursos/Turmas (EBD), Matrículas |
| **Organização** | Eventos/Agenda, Presenças (check-in), Escalas de Serviço, Espaços, Reservas, Check-in Infantil, Comunicados |
| **Financeiro** | Realizar Pagamento (simulado), Pagamentos, Contribuições, Contas e Caixas, Lançamentos Financeiros |
| **Patrimônio** | Bens, Manutenções |
| **Controle** | Usuários e perfis, Logs de Auditoria, Tabelas de Domínio |

### Processo de pagamento simulado
1. O tesoureiro abre *Financeiro → Realizar Pagamento* e informa igreja, contribuinte (opcional), tipo, valor e forma.
2. A **cadeia de validação** confere valor, parcelas (1–12, só em crédito) e dados do cartão (formato).
3. A **fábrica** escolhe a **estratégia** da forma de pagamento e simula o resultado:

| Forma | Resultado simulado |
|---|---|
| PIX | `PENDENTE` – gera chave e “copia e cola” fictícios |
| Cartão de débito | `APROVADO` (cartão terminado em **0** → `RECUSADO`) |
| Cartão de crédito | `APROVADO` com parcelas (terminado em **0** → `RECUSADO`) |
| Dinheiro | `APROVADO` com número de recibo |
| Boleto | `PENDENTE` – linha digitável e vencimento (+3 dias) |
| Transferência / Cheque / Depósito | `AGUARDANDO_CONFIRMACAO` |
| Carteira digital | `APROVADO` com token |
| Débito automático | `AGENDADO` para o mês seguinte |

4. Contribuição e pagamento são gravados na mesma transação.
5. Ao **aprovar** (na hora ou ao *confirmar* depois), o evento `PagamentoAprovadoEvento` faz o sistema **lançar automaticamente a receita** (categoria *Dízimos* ou *Ofertas*) em *Lançamentos Financeiros*. Ao **estornar**, é lançado o *Estorno de Receita*.

### Segurança e auditoria
- Login por sessão HTTP; senhas com **PBKDF2-HMAC-SHA256** (120 mil iterações, sal aleatório).
- Todas as telas (exceto login e autocadastro) exigem autenticação.
- Toda inclusão/alteração/exclusão e login/logout gera registro em *Logs de Auditoria*.
- Consultas dinâmicas por nome de tabela passam por **listas de permissão** (anti SQL Injection); todos os demais SQLs usam parâmetros `?`.
- Textos vazios dos formulários são gravados como `NULL`.

---

## 4. Modelo de dados

Scripts na pasta `banco/`: `01_criar_banco.sql`, `02_criar_tabelas.sql` (47 tabelas, chaves estrangeiras e índices) e `03_popular_dados.sql` (**10 registros por tabela**).

| Tabela | Descrição | Registros de exemplo |
|---|---|---|
| `estado_civil` | Estados Civis (domínio) | 10 |
| `situacao_membro` | Situações do Membro (domínio) | 10 |
| `cargo_eclesiastico` | Cargos Eclesiásticos (domínio) | 10 |
| `tipo_evento` | Tipos de Evento (domínio) | 10 |
| `forma_pagamento` | Formas de Pagamento (domínio) | 10 |
| `status_pagamento` | Status de Pagamento (domínio) | 10 |
| `tipo_contribuicao` | Tipos de Contribuição (domínio) | 10 |
| `categoria_financeira` | Categorias Financeiras (domínio) | 10 |
| `tipo_movimento` | Tipos de Movimento Financeiro (domínio) | 10 |
| `perfil_acesso` | Perfis de Acesso (domínio) | 10 |
| `parentesco` | Parentescos (domínio) | 10 |
| `situacao_patrimonio` | Situações do Patrimônio (domínio) | 10 |
| `categoria_patrimonio` | Categorias de Patrimônio (domínio) | 10 |
| `tipo_grupo` | Tipos de Grupo (domínio) | 10 |
| `tipo_comunicado` | Tipos de Comunicado (domínio) | 10 |
| `situacao_matricula` | Situações de Matrícula (domínio) | 10 |
| `origem_visitante` | Origens de Visitante (domínio) | 10 |
| `situacao_escala` | Situações de Escala (domínio) | 10 |
| `situacao_reserva` | Situações de Reserva de Espaço (domínio) | 10 |
| `tipo_atendimento` | Tipos de Atendimento Pastoral (domínio) | 10 |
| `igreja` | Igrejas | 10 |
| `familia` | Famílias | 10 |
| `membro` | Membros | 10 |
| `usuario` | Usuários | 10 |
| `ministerio` | Ministérios | 10 |
| `ministerio_membro` | Voluntários dos Ministérios | 10 |
| `grupo` | Grupos e Células | 10 |
| `grupo_membro` | Participantes dos Grupos | 10 |
| `evento` | Eventos e Agenda | 10 |
| `presenca` | Presenças (Check-in) | 10 |
| `espaco` | Espaços | 10 |
| `reserva_espaco` | Reservas de Espaços | 10 |
| `escala` | Escalas de Serviço | 10 |
| `visitante` | Visitantes | 10 |
| `curso` | Cursos e Turmas (Ensino) | 10 |
| `matricula` | Matrículas | 10 |
| `contribuicao` | Contribuições (Dízimos e Ofertas) | 10 |
| `conta_bancaria` | Contas e Caixas | 10 |
| `pagamento` | Pagamentos | 10 |
| `lancamento_financeiro` | Lançamentos Financeiros | 10 |
| `patrimonio` | Patrimônio (Bens) | 10 |
| `manutencao_patrimonio` | Manutenções de Patrimônio | 10 |
| `pedido_oracao` | Pedidos de Oração | 10 |
| `comunicado` | Comunicados (Mural) | 10 |
| `atendimento_pastoral` | Atendimentos Pastorais | 10 |
| `checkin_infantil` | Check-in Infantil | 10 |
| `log_auditoria` | Logs de Auditoria | 10 |

---

## 5. Rotas principais

| Rota | Função |
|---|---|
| `/login`, `/sair` | autenticação |
| `/` | painel |
| `/{tela}` | lista (ex.: `/membros`, `/eventos`) |
| `/{tela}/novo` | cadastro (GET exibe o formulário, POST insere) |
| `/{tela}/{id}/editar` | edição (GET exibe, POST atualiza) |
| `/{tela}/{id}/excluir` | exclusão (POST) |
| `/pagamentos`, `/pagamentos/novo`, `/pagamentos/{id}/comprovante`, `/confirmar`, `/cancelar`, `/estornar` | processo de pagamento |
| `/dominios`, `/dominios/{tabela}` | tabelas de domínio |
| `/autocadastro?igreja={id}` | autocadastro público de visitantes (use em QR Code) |

## 6. Como evoluir
- **Nova forma de pagamento:** inserir o registro em `forma_pagamento` e criar uma classe `@Component` que estenda `EstrategiaPagamentoBase`.
- **Nova tela:** criar a tabela, o modelo, a porta, o adaptador JDBC, o serviço (estendendo `ServicoCrudPadrao`), o controlador e os templates seguindo o padrão existente.
- Sugestões futuras: controle de acesso por perfil (RBAC), relatórios em PDF/Excel, integração real com gateway de pagamento, envio de e-mail/WhatsApp, aplicativo móvel e migrações Flyway.

## 7. Observações de qualidade
- As telas CRUD seguem um mesmo padrão; a lógica específica está nos serviços (ganchos `validarRegras`, `antesDeInserir`, `antesDeAtualizar`).
- Documentação de uso para o usuário final: [`manual.md`](manual.md).

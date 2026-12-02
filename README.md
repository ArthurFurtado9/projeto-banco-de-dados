# Sistema de Reserva de Salas e Laboratórios

**Integrantes:**
- Arthur Bruno Venancio Furtado
- Felipe Bernardo Moreira

Aplicação CLI simples em Python conectada ao PostgreSQL, onde toda a lógica de negócio, validação de conflitos, auditoria e controle de acesso fica concentrada no banco de dados.

---

## Estrutura do Projeto

```text
├── sql/
│   ├── 01_init.sql       # tabelas (Schema), regras de integridade (constraints), gatilhos (triggers), funções (functions), consultas salvas (views) e usuário de acesso (role app_reservas)
│   ├── 02_seed.sql       # Dados iniciais e carga de 12.000 reservas com generate_series
│   └── 03_consultas.sql  # 5 consultas analíticas e comparativo EXPLAIN ANALYZE com 2 índices
├── prints/               # Prints do EXPLAIN ANALYZE antes e depois dos índices
├── app.py                # Interface CLI em Python (psycopg, sem ORM)
├── requirements.txt      # Dependência Python
├── docker-compose.yml    # Container PostgreSQL opcional
└── README.md             # Documentação do banco e testes
```

---

## Modelagem do Banco de Dados

### Modelo Conceitual (Entidades e Relacionamentos)

- **USUARIO** (1,N) realiza **RESERVA** (1,1)
- **SALA** (1,N) recebe **RESERVA** (1,1)
- **SALA** (0,N) possui **RECURSO** (0,N) — relacionamento N:N com atributo `quantidade` (materializado em `SALA_RECURSO`)
- **RESERVA** (1,N) gera **LOG_RESERVA** (0,1)

### DER Lógico

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : "realiza"
    SALA ||--o{ RESERVA : "possui"
    SALA ||--o{ SALA_RECURSO : "contem"
    RECURSO ||--o{ SALA_RECURSO : "alocado_em"
    RESERVA ||--o{ LOG_RESERVA : "auditoria"

    USUARIO {
        int id PK
        varchar nome
        email_institucional email UK
        tipo_usuario_enum tipo
        varchar matricula UK
    }
    SALA {
        int id PK
        varchar nome
        varchar predio
        int capacidade
        varchar tipo
        boolean ativa
    }
    RECURSO {
        int id PK
        varchar nome UK
        text descricao
    }
    SALA_RECURSO {
        int sala_id PK,FK
        int recurso_id PK,FK
        int quantidade
    }
    RESERVA {
        int id PK
        int sala_id FK
        int usuario_id FK
        tstzrange periodo
        varchar finalidade
        status_reserva_enum status
        timestamptz criado_em
    }
    LOG_RESERVA {
        bigint id PK
        int reserva_id FK
        varchar operacao
        jsonb dados_anteriores
        jsonb dados_novos
        varchar usuario_banco
        timestamptz data_hora
    }
```

### Justificativa da 3ª Forma Normal (3FN)

- **1FN:** Todos os atributos são atômicos e não existem grupos repetitivos em uma mesma coluna (os recursos de cada sala foram separados na tabela associativa `sala_recurso`).
- **2FN:** Todas as tabelas possuem chave primária definida e os atributos não-chave dependem da chave completa. Em `sala_recurso(sala_id, recurso_id)`, `quantidade` depende da combinação inteira da sala e do recurso.
- **3FN:** Não existem dependências transitivas entre atributos não-chave. Informações do usuário (`nome`, `email`) ficam apenas em `usuario` e informações da sala (`predio`, `capacidade`) ficam apenas em `sala`, referenciadas por chave estrangeira em `reserva`.

### Justificativa das Políticas de `ON DELETE`

- `sala_recurso.sala_id -> ON DELETE CASCADE`: ao remover uma sala, seus vínculos de recursos são removidos junto.
- `sala_recurso.recurso_id -> ON DELETE RESTRICT`: impede excluir um recurso enquanto ele estiver alocado em alguma sala.
- `reserva.sala_id` e `reserva.usuario_id -> ON DELETE RESTRICT`: preserva a integridade do histórico impedindo apagar salas ou usuários que possuem reservas.
- `log_reserva.reserva_id -> ON DELETE SET NULL`: mantém o registro histórico de auditoria mesmo se uma reserva for removida administrativamente.

---

## Como Executar

### 1. Banco de Dados (PostgreSQL)

Execute os scripts da pasta `sql/` na ordem abaixo (via pgAdmin, DBeaver ou `psql`):

1. `sql/01_init.sql`
2. `sql/02_seed.sql`
3. `sql/03_consultas.sql` *(para rodar as 5 consultas analíticas e criar os 2 índices de desempenho)*

### 2. Aplicação Python

```bash
pip install -r requirements.txt
python app.py
```

A aplicação conecta usando a role restrita `app_reservas` e disponibiliza as 4 operações no menu:
1. Listar agenda de uma sala no dia (`v_agenda_dia`)
2. Criar reserva (`criar_reserva`)
3. Cancelar reserva (`cancelar_reserva`)
4. Relatório de ocupação mensal (`mv_ocupacao_mensal` + `taxa_ocupacao`)

---

## Análise de Desempenho (`EXPLAIN ANALYZE`)

Foram criados 2 índices sobre a tabela `reserva` (populada com 12.000 registros) e comparados os planos de execução com `EXPLAIN (ANALYZE, BUFFERS)` antes e depois:

| Índice | Antes | Depois | Melhoria |
| :--- | :--- | :--- | :--- |
| `idx_reserva_usr_status` `(usuario_id, status)` | 156 buffers, 468 linhas descartadas, `0.318 ms` | 98 buffers, 0 linhas descartadas, `0.133 ms` | ~2,4x mais rápido |
| `idx_reserva_inicio` `((lower(periodo)))` | `Seq Scan`, 149 buffers, 11.524 linhas descartadas, `1.507 ms` | `Bitmap Index Scan`, 10 buffers, 0 linhas descartadas, `0.218 ms` | ~6,9x mais rápido (~93% menos páginas lidas) |

### Índice 1: Busca por usuário e status (`idx_reserva_usr_status`)

Antes do índice composto, o PostgreSQL utilizava o índice parcial `sem_conflito` (que filtra apenas `status = 'ATIVA'`) e precisava descartar 468 linhas no filtro de `usuario_id = 2`. Com o índice `(usuario_id, status)`, foi direto nos 135 registros desejados, reduzindo os buffers lidos de 156 para 98 e o tempo de `0.318 ms` para `0.133 ms`.

**Antes:**
![Índice 1 - Antes](prints/indice1_antes.png)

**Depois:**
![Índice 1 - Depois](prints/indice1_depois.jpg)

### Índice 2: Filtro por data de início (`idx_reserva_inicio`)

Antes do índice de expressão em `lower(periodo)`, o banco executava um `Seq Scan` percorrendo todas as 12.000 reservas (descartando 11.524 linhas e lendo 149 buffers em `1.507 ms`). Após criar o índice, o plano mudou para `Bitmap Index Scan`, lendo apenas 10 buffers em `0.218 ms`.

**Antes:**
![Índice 2 - Antes](prints/indice2_antes.jpg)

**Depois:**
![Índice 2 - Depois](prints/indice2_depois.jpg)

---

## Testes de Concorrência e Segurança

### Concorrência (Duas Sessões Simultâneas)

Para validar que duas sessões simultâneas não conseguem reservar a mesma sala no mesmo horário:

1. **Sessão 1:**
   ```sql
   BEGIN;
   SELECT criar_reserva(1, 1, '2026-12-20 14:00:00-03', '2026-12-20 16:00:00-03', 'Palestra');
   ```
2. **Sessão 2 (antes do `COMMIT` da Sessão 1):**
   ```sql
   BEGIN;
   SELECT criar_reserva(1, 2, '2026-12-20 15:00:00-03', '2026-12-20 17:00:00-03', 'Reuniao');
   ```
   A Sessão 2 fica bloqueada aguardando a resolução do índice GIST pela Sessão 1.
3. **Sessão 1:**
   ```sql
   COMMIT;
   ```
4. **Resultado na Sessão 2:** Assim que a Sessão 1 confirma, a constraint `sem_conflito` (`EXCLUDE USING gist`) rejeita a Sessão 2 com a mensagem:
   `ERROR: Conflito: A sala ja possui reserva ativa neste horario.`

### Segurança (`app_reservas`)

A role `app_reservas` não possui acesso direto às tabelas físicas, apenas `SELECT` nas views e `EXECUTE` nas funções (`SECURITY DEFINER`):

```sql
SET ROLE app_reservas;
SELECT * FROM reserva;       -- ERROR: permission denied for table reserva
SELECT * FROM v_agenda_dia;  -- Executa normalmente
RESET ROLE;
```

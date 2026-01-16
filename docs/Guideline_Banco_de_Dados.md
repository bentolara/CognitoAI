# Guideline de Banco de Dados - CognitoAI

## Sumário Executivo

Este documento estabelece padrões e práticas para modelagem, design, implementação e manutenção de bancos de dados no projeto CognitoAI. Define convenções de nomenclatura, estratégias de otimização, segurança e gestão de dados.

## Objetivos

- Garantir consistência na modelagem de dados
- Estabelecer convenções de nomenclatura claras
- Promover performance e escalabilidade
- Assegurar integridade e segurança dos dados
- Facilitar manutenção e evolução do schema

## Princípios Fundamentais

### 1. Normalização
- Aplicar normalização até 3NF (Terceira Forma Normal)
- Desnormalizar conscientemente apenas quando necessário para performance
- Documentar decisões de desnormalização

### 2. Integridade
- Usar constraints do banco de dados
- Validar dados em múltiplas camadas (aplicação + banco)
- Garantir consistência referencial

### 3. Performance
- Indexar adequadamente
- Evitar queries N+1
- Usar pagination em listas
- Monitorar queries lentas

### 4. Segurança
- Criptografar dados sensíveis
- Controle de acesso granular
- Audit logs para operações críticas
- Sanitização de inputs (SQL Injection)

### 5. Manutenibilidade
- Nomenclatura clara e consistente
- Documentação de schema
- Versionamento de migrations
- Rollback strategy

## Tecnologias

### Database Principal

**PostgreSQL 14+**

**Razões**:
- ACID compliance
- Suporte robusto a JSON
- Excelente performance
- Extensibilidade
- Community support

**Alternativas**:
- MySQL/MariaDB (se necessário)
- SQLite (desenvolvimento local)

### Cache Layer

**Redis**

**Uso**:
- Cache de queries frequentes
- Session storage
- Rate limiting
- Pub/Sub

### Message Queue

**PostgreSQL + PgBouncer** ou **RabbitMQ**

**Uso**:
- Background jobs
- Processamento assíncrono
- Event sourcing

## Convenções de Nomenclatura

### Regras Gerais

- **Idioma**: Inglês
- **Case**: snake_case (minúsculas com underscore)
- **Singular vs Plural**: Tabelas em plural, colunas em singular
- **Clareza**: Nomes descritivos e sem ambiguidade
- **Comprimento**: Máximo 63 caracteres (limite PostgreSQL)

### Tabelas

**Formato**: `plural_noun`

**Exemplos**:
```sql
users
products
orders
order_items
user_preferences
```

**Não fazer**:
```sql
tbl_users      -- Prefixo desnecessário
User           -- Não usar PascalCase
user_table     -- Sufixo redundante
```

### Colunas

**Formato**: `singular_noun` ou `adjective_noun`

**Exemplos**:
```sql
id
email
first_name
created_at
is_active
total_amount
```

**Tipos específicos**:

**IDs**:
```sql
id              -- Primary key da tabela
user_id         -- Foreign key
external_id     -- ID de sistema externo
```

**Timestamps**:
```sql
created_at      -- Data de criação
updated_at      -- Data de última atualização
deleted_at      -- Soft delete
published_at    -- Data de publicação
```

**Booleans**:
```sql
is_active
is_verified
has_subscription
can_edit
should_notify
```

**Amounts/Valores**:
```sql
total_amount
unit_price
discount_percentage
quantity
```

### Indexes

**Formato**: `idx_[table]_[columns]`

**Exemplos**:
```sql
idx_users_email
idx_orders_user_id_created_at
idx_products_category_id
```

**Unique Indexes**:
```sql
unq_users_email
unq_products_sku
```

### Constraints

**Primary Key**:
```sql
pk_[table]

pk_users
pk_orders
```

**Foreign Key**:
```sql
fk_[table]_[referenced_table]

fk_orders_users
fk_order_items_orders
fk_order_items_products
```

**Check Constraints**:
```sql
chk_[table]_[column]_[condition]

chk_users_email_format
chk_products_price_positive
chk_orders_status_valid
```

**Unique Constraints**:
```sql
unq_[table]_[columns]

unq_users_email
unq_products_sku
```

### Views

**Formato**: `v_[descriptive_name]`

**Exemplos**:
```sql
v_active_users
v_order_summary
v_monthly_revenue
```

### Stored Procedures/Functions

**Formato**: `sp_[action]_[entity]` ou `fn_[purpose]`

**Exemplos**:
```sql
sp_create_order
sp_calculate_discount
fn_get_user_full_name
fn_validate_email
```

### Triggers

**Formato**: `trg_[table]_[action]_[timing]`

**Exemplos**:
```sql
trg_users_update_updated_at_before
trg_orders_audit_after_insert
```

## Modelagem de Dados

### Schema de Exemplo

```sql
-- Users table
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    
    CONSTRAINT unq_users_email UNIQUE (email),
    CONSTRAINT chk_users_email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

-- Indexes
CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_is_active ON users(is_active) WHERE is_active = TRUE;
```

### Tipos de Dados

#### Números

**Inteiros**:
```sql
SMALLINT        -- -32768 to 32767
INTEGER         -- -2147483648 to 2147483647
BIGINT          -- -9223372036854775808 to 9223372036854775807
SERIAL          -- Auto-incrementing INTEGER
BIGSERIAL       -- Auto-incrementing BIGINT
```

**Uso**:
- `BIGSERIAL` para IDs (permite crescimento)
- `INTEGER` para contadores, quantidades
- `SMALLINT` para enums pequenos (status, etc.)

**Decimais**:
```sql
DECIMAL(precision, scale)  -- Exato
NUMERIC(precision, scale)  -- Exato (igual DECIMAL)
REAL                       -- Float de 4 bytes
DOUBLE PRECISION           -- Float de 8 bytes
```

**Uso**:
- `DECIMAL(10,2)` para valores monetários
- `DECIMAL(5,2)` para percentuais
- Evitar FLOAT para dinheiro (imprecisão)

#### Strings

```sql
CHAR(n)           -- Tamanho fixo
VARCHAR(n)        -- Tamanho variável com limite
TEXT              -- Tamanho variável sem limite
```

**Uso**:
- `VARCHAR(255)` para emails, usernames
- `VARCHAR(100)` para nomes
- `TEXT` para descrições, comentários
- `CHAR(2)` para códigos fixos (país, estado)

#### Data e Hora

```sql
DATE              -- Apenas data (YYYY-MM-DD)
TIME              -- Apenas hora (HH:MM:SS)
TIMESTAMP         -- Data e hora
TIMESTAMPTZ       -- Data e hora com timezone
```

**Uso**:
- `TIMESTAMPTZ` preferível (timezone aware)
- `DATE` para datas de nascimento, vencimentos
- Sempre usar UTC no banco

#### Boolean

```sql
BOOLEAN           -- TRUE, FALSE, NULL
```

**Uso**:
- Flags, estados binários
- Sempre com default (TRUE ou FALSE)

#### JSON

```sql
JSON              -- Armazena JSON como texto
JSONB             -- Armazena JSON binário (indexável)
```

**Uso**:
- `JSONB` preferível (performance e indexes)
- Metadados flexíveis
- Configurações
- Dados semi-estruturados

#### Arrays

```sql
INTEGER[]
VARCHAR[]
```

**Uso**:
- Tags, labels
- Listas simples
- Evitar para relacionamentos (usar tabela junction)

### Primary Keys

**Padrão**: BIGSERIAL

```sql
id BIGSERIAL PRIMARY KEY
```

**Alternativas**:

**UUID** (quando necessário distribuição global):
```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid()
```

**Composite Keys** (evitar quando possível):
```sql
PRIMARY KEY (user_id, role_id)
```

### Foreign Keys

**Sempre usar constraints de FK**:

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    
    CONSTRAINT fk_orders_users 
        FOREIGN KEY (user_id) 
        REFERENCES users(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

**ON DELETE Options**:
- `RESTRICT`: Impede deleção (padrão, mais seguro)
- `CASCADE`: Deleta registros relacionados
- `SET NULL`: Define FK como NULL
- `SET DEFAULT`: Define valor default

**Quando usar cada um**:
- `RESTRICT`: Padrão para a maioria
- `CASCADE`: Relações fortes (order → order_items)
- `SET NULL`: Relações opcionais
- `SET DEFAULT`: Raramente necessário

### Indexes

#### Quando Criar Index

✅ **Criar index para**:
- Colunas usadas em WHERE clauses frequentemente
- Foreign keys
- Colunas usadas em JOINs
- Colunas usadas em ORDER BY
- Colunas únicas (email, username)

❌ **Evitar index para**:
- Tabelas muito pequenas (< 1000 rows)
- Colunas com baixa cardinalidade (poucos valores únicos)
- Colunas raramente consultadas
- Tabelas com muitos writes

#### Tipos de Index

**B-tree** (padrão):
```sql
CREATE INDEX idx_users_email ON users(email);
```

**Partial Index**:
```sql
-- Apenas registros ativos
CREATE INDEX idx_users_active_email 
ON users(email) 
WHERE is_active = TRUE AND deleted_at IS NULL;
```

**Composite Index**:
```sql
-- Ordem importa! (user_id, created_at)
CREATE INDEX idx_orders_user_created 
ON orders(user_id, created_at);
```

**GIN (Generalized Inverted Index)** - Para JSON, arrays:
```sql
CREATE INDEX idx_products_tags ON products USING GIN(tags);
CREATE INDEX idx_metadata ON users USING GIN(metadata);
```

**Full Text Search**:
```sql
CREATE INDEX idx_products_search 
ON products 
USING GIN(to_tsvector('portuguese', name || ' ' || description));
```

### Soft Deletes

**Implementação**:

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    deleted_at TIMESTAMP,
    
    -- Outros campos...
);

-- Index para queries de registros ativos
CREATE INDEX idx_products_active 
ON products(id) 
WHERE deleted_at IS NULL;
```

**Queries**:
```sql
-- Listar ativos
SELECT * FROM products WHERE deleted_at IS NULL;

-- Soft delete
UPDATE products SET deleted_at = CURRENT_TIMESTAMP WHERE id = 123;

-- Restaurar
UPDATE products SET deleted_at = NULL WHERE id = 123;
```

### Audit Logs

**Tabela de Auditoria**:

```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    table_name VARCHAR(100) NOT NULL,
    record_id BIGINT NOT NULL,
    action VARCHAR(20) NOT NULL, -- INSERT, UPDATE, DELETE
    old_data JSONB,
    new_data JSONB,
    changed_by BIGINT,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    
    CONSTRAINT fk_audit_logs_users 
        FOREIGN KEY (changed_by) 
        REFERENCES users(id)
);

CREATE INDEX idx_audit_logs_table_record 
ON audit_logs(table_name, record_id);

CREATE INDEX idx_audit_logs_changed_at 
ON audit_logs(changed_at);
```

**Trigger de Auditoria**:

```sql
CREATE OR REPLACE FUNCTION fn_audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
    IF (TG_OP = 'DELETE') THEN
        INSERT INTO audit_logs(table_name, record_id, action, old_data)
        VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', row_to_json(OLD));
        RETURN OLD;
    ELSIF (TG_OP = 'UPDATE') THEN
        INSERT INTO audit_logs(table_name, record_id, action, old_data, new_data)
        VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW));
        RETURN NEW;
    ELSIF (TG_OP = 'INSERT') THEN
        INSERT INTO audit_logs(table_name, record_id, action, new_data)
        VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', row_to_json(NEW));
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Aplicar a tabelas críticas
CREATE TRIGGER trg_users_audit
AFTER INSERT OR UPDATE OR DELETE ON users
FOR EACH ROW EXECUTE FUNCTION fn_audit_trigger();
```

## Migrations

### Versionamento

**Formato de nome**:
```
V{version}__{description}.sql
V001__create_users_table.sql
V002__add_email_index.sql
V003__create_orders_table.sql
```

**Ferramentas**:
- Flyway
- Liquibase
- Alembic (Python)
- Knex.js (Node.js)
- Entity Framework Migrations (.NET)

### Estrutura de Migration

```sql
-- Migration: V001__create_users_table.sql
-- Description: Initial users table with authentication fields
-- Author: Dev Team
-- Date: 2026-01-16

-- UP Migration
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX unq_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);

-- Seed data (se necessário)
INSERT INTO users (email, password_hash, first_name, last_name)
VALUES ('admin@cognitoai.com', '$2a$10$...', 'Admin', 'User');

COMMENT ON TABLE users IS 'User accounts and authentication';
COMMENT ON COLUMN users.password_hash IS 'Bcrypt hashed password';
```

### Rollback

```sql
-- Migration Down: V001__create_users_table_down.sql
-- Rollback for V001__create_users_table.sql

DROP TABLE IF EXISTS users CASCADE;
```

### Boas Práticas de Migrations

✅ **Fazer**:
- Uma migration por mudança lógica
- Testar em ambiente de dev/staging primeiro
- Incluir rollback script
- Documentar mudanças complexas
- Usar transações quando possível
- Backup antes de migrations grandes

❌ **Evitar**:
- Editar migrations já aplicadas em produção
- Migrations muito grandes
- Mudanças irreversíveis sem backup
- Dados hardcoded (use seeds separados)

## Performance e Otimização

### Query Optimization

**1. Usar EXPLAIN ANALYZE**:
```sql
EXPLAIN ANALYZE
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.is_active = TRUE
GROUP BY u.id;
```

**2. Evitar SELECT ***:
```sql
-- Ruim
SELECT * FROM users;

-- Bom
SELECT id, email, first_name, last_name FROM users;
```

**3. Usar LIMIT com OFFSET cuidadosamente**:
```sql
-- Ruim para grandes offsets
SELECT * FROM products ORDER BY id LIMIT 10 OFFSET 100000;

-- Melhor: Keyset pagination
SELECT * FROM products 
WHERE id > 100000 
ORDER BY id 
LIMIT 10;
```

**4. Evitar N+1 Queries**:
```sql
-- Ruim: 1 query + N queries
SELECT * FROM users;
-- Para cada user:
SELECT * FROM orders WHERE user_id = ?;

-- Bom: 1 query com JOIN
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

**5. Usar EXISTS ao invés de COUNT**:
```sql
-- Ruim
SELECT COUNT(*) FROM orders WHERE user_id = 123;
-- Se apenas quer saber se existe

-- Bom
SELECT EXISTS(SELECT 1 FROM orders WHERE user_id = 123);
```

### Indexing Strategy

**Diretrizes**:

1. **Colunas de WHERE**: Index em colunas filtradas frequentemente
2. **Ordem em Composite Index**: Coluna mais seletiva primeiro
3. **Covering Index**: Incluir colunas consultadas para evitar table scan
4. **Partial Index**: Para queries com condições frequentes

**Exemplo de Covering Index**:
```sql
-- Query frequente:
SELECT id, name, price FROM products 
WHERE category_id = 5 AND is_active = TRUE;

-- Covering index:
CREATE INDEX idx_products_category_active_covering
ON products(category_id, is_active)
INCLUDE (name, price)
WHERE is_active = TRUE;
```

### Connection Pooling

**Configuração Recomendada** (PgBouncer):

```ini
[databases]
cognitoai = host=localhost port=5432 dbname=cognitoai

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
reserve_pool_size = 5
reserve_pool_timeout = 5
```

**Limites por ambiente**:
- **Development**: 10-20 conexões
- **Staging**: 25-50 conexões
- **Production**: 50-100 conexões (ajustar conforme carga)

### Caching Strategy

**1. Application-level Cache (Redis)**:
```
Cache de:
- Queries frequentes e imutáveis
- Session data
- Rate limiting counters
- Computed values

TTL: 5-60 minutos dependendo da volatilidade
```

**2. Database Query Cache**:
```sql
-- PostgreSQL: Prepared Statements
PREPARE get_user AS
SELECT * FROM users WHERE id = $1;

EXECUTE get_user(123);
```

**3. Materialized Views**:
```sql
-- Para reports complexos
CREATE MATERIALIZED VIEW mv_monthly_revenue AS
SELECT 
    DATE_TRUNC('month', created_at) as month,
    SUM(total_amount) as revenue,
    COUNT(*) as order_count
FROM orders
GROUP BY DATE_TRUNC('month', created_at);

CREATE INDEX idx_mv_monthly_revenue_month 
ON mv_monthly_revenue(month);

-- Refresh periódico
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_revenue;
```

## Segurança

### Criptografia de Dados

**Dados em Trânsito**:
- SSL/TLS obrigatório
- Certificados válidos

**Dados em Repouso**:
```sql
-- PGP para colunas sensíveis
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypt
INSERT INTO users (email, ssn_encrypted)
VALUES ('user@example.com', pgp_sym_encrypt('123-45-6789', 'encryption_key'));

-- Decrypt
SELECT email, pgp_sym_decrypt(ssn_encrypted, 'encryption_key') as ssn
FROM users;
```

**Hashing de Senhas**:
```sql
-- Nunca armazenar senhas em plain text
-- Usar bcrypt, argon2, ou scrypt na aplicação

-- Validação (exemplo conceitual)
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Criar hash
SELECT crypt('password123', gen_salt('bf', 10));

-- Validar
SELECT password_hash = crypt('password123', password_hash) as is_valid
FROM users WHERE email = 'user@example.com';
```

### Controle de Acesso

**Usuários do Banco**:

```sql
-- Usuário de aplicação (apenas DML)
CREATE USER app_user WITH PASSWORD 'strong_password';
GRANT CONNECT ON DATABASE cognitoai TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_user;

-- Usuário readonly (reports)
CREATE USER readonly_user WITH PASSWORD 'strong_password';
GRANT CONNECT ON DATABASE cognitoai TO readonly_user;
GRANT USAGE ON SCHEMA public TO readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

-- Admin (DDL)
CREATE USER db_admin WITH PASSWORD 'strong_password';
GRANT ALL PRIVILEGES ON DATABASE cognitoai TO db_admin;
```

**Row Level Security (RLS)**:

```sql
-- Habilitar RLS
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Política: usuários só veem seus próprios documentos
CREATE POLICY user_documents_policy ON documents
FOR ALL
TO app_user
USING (user_id = current_setting('app.current_user_id')::BIGINT);

-- Na aplicação, set user context:
SET app.current_user_id = 123;
```

### SQL Injection Prevention

**1. Prepared Statements** (obrigatório):
```javascript
// Ruim - SQL Injection vulnerability
const query = `SELECT * FROM users WHERE email = '${userInput}'`;

// Bom - Parameterized query
const query = 'SELECT * FROM users WHERE email = $1';
db.query(query, [userInput]);
```

**2. Input Validation**:
- Validar tipo de dados
- Whitelist de caracteres permitidos
- Escape de caracteres especiais

**3. Princípio do Menor Privilégio**:
- App não deve ter acesso DROP, TRUNCATE
- Usar diferentes usuários para diferentes serviços

## Backup e Recuperação

### Estratégia de Backup

**Tipos**:

1. **Full Backup** (Diário):
```bash
pg_dump -Fc cognitoai > backup_$(date +%Y%m%d).dump
```

2. **Incremental/WAL** (Contínuo):
```bash
# Configurar WAL archiving
archive_mode = on
archive_command = 'cp %p /backup/wal/%f'
```

3. **Snapshot** (Cloud):
- RDS: Automated snapshots
- Azure: Automated backups
- GCP: Automated backups

**Frequência**:
- Full backup: Diário (3h da manhã)
- WAL archiving: Contínuo
- Snapshots: A cada 6 horas
- Retenção: 30 dias

### Restauração

**From Dump**:
```bash
pg_restore -d cognitoai backup_20260116.dump
```

**Point-in-Time Recovery (PITR)**:
```bash
# recovery.conf
restore_command = 'cp /backup/wal/%f %p'
recovery_target_time = '2026-01-16 10:30:00'
```

**Teste de Restore**:
- Mensal: Teste de restore completo
- Validar integridade dos dados
- Documentar tempo de restore

## Monitoramento

### Métricas Importantes

**Performance**:
- Query execution time
- Slow query log (> 1 segundo)
- Connection count
- Cache hit ratio (> 90%)
- Index usage

**Capacidade**:
- Database size
- Table sizes
- Transaction rate
- Deadlocks
- Lock waits

**Tools**:
- pg_stat_statements
- pg_stat_activity
- pgBadger
- Datadog / New Relic
- Grafana + Prometheus

### Alertas

```yaml
Alerta Crítico:
  - Connection pool > 90%
  - Slow queries > 5s
  - Disk usage > 85%
  - Replication lag > 10s

Alerta Warning:
  - Connection pool > 70%
  - Slow queries > 2s
  - Disk usage > 70%
  - Cache hit ratio < 90%
```

## Checklist de Database

### Design
- [ ] Schema normalizado (3NF)
- [ ] Primary keys em todas as tabelas
- [ ] Foreign keys com constraints
- [ ] Indexes apropriados
- [ ] Nomenclatura consistente
- [ ] Tipos de dados apropriados
- [ ] Timestamps (created_at, updated_at)

### Segurança
- [ ] SSL/TLS configurado
- [ ] Dados sensíveis criptografados
- [ ] Controle de acesso implementado
- [ ] Prepared statements usados
- [ ] Audit logs para tabelas críticas
- [ ] Backup automático configurado

### Performance
- [ ] Queries otimizadas (EXPLAIN)
- [ ] Indexes criados para queries frequentes
- [ ] Connection pooling configurado
- [ ] Caching implementado
- [ ] Monitoramento ativo

### Manutenção
- [ ] Migrations versionadas
- [ ] Rollback scripts disponíveis
- [ ] Documentação atualizada
- [ ] Testes de backup/restore
- [ ] Plano de disaster recovery

## Ferramentas Recomendadas

**IDE/Clients**:
- DBeaver (free, multi-platform)
- pgAdmin (PostgreSQL oficial)
- TablePlus (macOS)
- DataGrip (JetBrains)

**Migration Tools**:
- Flyway
- Liquibase
- Alembic

**Monitoring**:
- pgBadger
- pg_stat_statements
- Datadog
- Grafana

**Performance**:
- EXPLAIN / EXPLAIN ANALYZE
- pg_stat_statements
- PgHero

## Referências

- PostgreSQL Official Documentation
- Database Design for Mere Mortals - Michael J. Hernandez
- SQL Performance Explained - Markus Winand
- High Performance PostgreSQL - Gregory Smith

---

**Versão**: 1.0  
**Data**: 2026-01-16  
**Mantido por**: Database Team CognitoAI

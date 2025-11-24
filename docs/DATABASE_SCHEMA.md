# SCHEMA DO BANCO DE DADOS - SaaS Consultoria Tecnica

## Estratégia: Multi-Tenant
- Todos dados em mesmo DB, isolados por TenantId
- Row Level Security (RLS) via PostgreSQL
- Escalável: read replicas, sharding by tenant_id

## TABELAS PRINCIPAIS

### tenants - Unidade de segregacao
id (UUID), name, slug (unique), plan, status, created_at

### users - OAuth Google + Local
id (UUID), tenant_id, email (unique), name, google_id, google_email, password_hash, oauth_provider

### subscriptions - Plano e status
id (UUID), tenant_id (unique), plan_id, status (trial/active/past_due/canceled), trial_ends_at, current_period_end

### payments - Histórico de cobranças
id (UUID), tenant_id, subscription_id, amount_cents, currency (BRL), payment_method (credit_card/pix_automatic/boleto), status, gateway_id, gateway_provider (stripe/vindi/pagbrasil)

### token_usage - Consumo por usuário
id (UUID), tenant_id, user_id, tokens_consumed, tokens_limit, model, created_at

### invoices - Faturas PDF
id (UUID), tenant_id, payment_id, invoice_number (unique), total_amount_cents, due_date, status (draft/sent/paid/overdue), pdf_url

### plans - Planos disponíveis
id (VARCHAR 50), name, price_cents (0 para trial), tokens_limit, features (JSONB), is_active

INSERT plans:
- trial: 0 BRL, 10k tokens/mes
- pro: 9900 centavos (R$99), ilimitado
- enterprise: 99900 centavos, features customizadas

## ÍNDICES
idx_users_tenant, idx_users_email, idx_users_google_id
idx_subscriptions_tenant, idx_payments_tenant_date, idx_token_usage_tenant_month

## FLUXO
1. Signup: cria tenant+user+subscription(trial) + 10k tokens gratis
2. Upgrade: pagamento Stripe/Pix -> subscriptions.status=active
3. Recorrência: cron verifica subscriptions.current_period_end -> novo payment

## MIDDLEWARE CHECK
Verifica subscription.status e token_limit. Retorna 402 se trial esgotado, 403 se inactive.

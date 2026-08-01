# Database Blueprint

## Entidades do MVP

- organizations
- users / profiles
- memberships
- brands
- brand_memberships
- projects
- campaigns
- deliveries
- delivery_versions
- delivery_files
- library_assets
- comments
- approvals
- publication_records
- notifications
- activity_logs
- audit_logs
- invitations
- settings

## Regras estruturais

- Todas as entidades operacionais possuem `organization_id`.
- Toda entrega possui `brand_id`.
- `project_id` e `campaign_id` são opcionais.
- `project_id` aceita apenas um projeto.
- Arquivos privados usam storage seguro e URLs temporárias.
- Comentários possuem `visibility`: `internal` ou `shared`.
- Aprovação registra versão, usuário, data e decisão.
- Publicação bloqueia aprovação posterior.
- Exclusões importantes usam soft delete.
- Histórico e auditoria são permanentes.

## Status de entrega

- planning
- production
- internal_review
- awaiting_approval
- changes_requested
- approved
- scheduled
- published
- completed
- archived

## Visibilidade

- internal
- shared
- brand_private

## Índices iniciais

- organization_id
- brand_id
- project_id
- campaign_id
- status
- publication_date
- due_date
- assigned_user_id
- created_at

# Permissions and Roles

## Papéis do MVP

- Owner
- Diretoria
- Atendimento
- Equipe
- Cliente Administrador
- Cliente Aprovador
- Cliente Colaborador

## Modelo

RBAC com escopo contextual.

## Regras

- usuário interno pode ter acesso a várias marcas;
- usuário externo só acessa marcas vinculadas;
- cliente aprovador pode aprovar;
- colaborador externo pode comentar, mas não aprovar;
- comentário interno nunca é compartilhado;
- ação mais restritiva prevalece em conflito;
- banco, servidor e interface aplicam permissões;
- interface não é segurança.

## Permissões críticas

- view
- create
- edit
- approve_internal
- approve_client
- request_changes
- schedule
- publish
- upload_file
- download_file
- manage_users
- manage_roles
- manage_settings
- view_audit

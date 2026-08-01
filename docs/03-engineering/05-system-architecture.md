# System Architecture

## Stack do MVP

- Next.js
- React
- TypeScript
- Tailwind CSS
- Supabase Auth
- PostgreSQL
- Row Level Security
- Supabase Storage
- Vercel
- GitHub

## Decisão de simplicidade

O MVP deve começar como uma aplicação Next.js única e modular.

Não usar monorepo, microsserviços, filas complexas ou Edge Functions sem necessidade concreta.

## Camadas

- Interface
- Ações de servidor / API
- Serviços de domínio
- Banco e políticas
- Storage
- Integrações futuras

## Segurança

- RLS;
- validação no servidor;
- arquivos privados;
- URLs temporárias;
- tokens no servidor;
- auditoria;
- isolamento por organização e marca.

## Deploy

- previews por pull request;
- produção a partir da branch principal;
- variáveis separadas por ambiente;
- migrations versionadas;
- rollback documentado.

## Observabilidade

- erros de aplicação;
- falhas de upload;
- falhas de autenticação;
- ações críticas;
- logs sem segredos.

# Authentication Module

## MVP

- cadastro apenas por convite;
- e-mail e senha;
- recuperação;
- sessão persistente;
- logout;
- desativação;
- redirecionamento por perfil;
- registro de eventos essenciais.

## Regras

- não existe cadastro público;
- não revelar se um e-mail está cadastrado;
- contas compartilhadas são proibidas;
- usuário desativado perde sessões;
- senha não é armazenada pela aplicação;
- usar Supabase Auth;
- links de recuperação e convite expiram;
- último Owner não pode ser removido sem substituto.

## Futuro

- MFA;
- Google;
- SSO;
- passkeys;
- autenticação adaptativa.

# Revisão de Consistência e Decisões Consolidadas

Este documento resolve contradições que surgiram durante a evolução do produto.

## 1. Arcocria Hub ou Arcocria OS?

- **Arcocria OS** é o ecossistema de longo prazo.
- **Arcocria Hub** é a experiência inicial de relacionamento e entregas.
- O MVP pode usar Arcocria Hub na interface e Arcocria OS na documentação interna.

## 2. Integração com Asana

Decisão final:

- o produto não dependerá estruturalmente do Asana;
- durante o beta, o Asana pode permanecer em paralelo;
- importação ou sincronização pode ser avaliada como migração;
- novos dados devem nascer no banco do Arcocria OS quando o fluxo estiver validado.

## 3. Google Drive ou storage próprio?

Decisão final:

- Supabase Storage será o armazenamento principal do MVP;
- Google Drive pode ser usado para migração ou integração futura;
- a marca nunca precisa acessar o Drive para usar o Hub.

## 4. Projeto e campanha

Decisão final:

- projeto pode existir sem campanha;
- campanha pode existir sem projeto;
- ambos pertencem a uma marca;
- entrega pode se vincular a projeto, campanha, aos dois ou a nenhum deles;
- toda entrega precisa de marca e contexto;
- entrega nunca pertence a dois projetos.

## 5. Campanha reutilizada

Uma campanha antiga pode ser usada como referência ou template.

Nova execução deve possuir novo período e histórico próprio.

## 6. Aprovação e prazo

- toda entrega em aprovação possui prazo;
- após publicação, não existe aprovação;
- publicação por ausência de retorno pode existir por regra contratual;
- no MVP, essa decisão será manual e auditada;
- publicação autônoma fica para versões futuras.

## 7. Usuários e marcas

Documento antigo afirmou que usuário pertenceria apenas à Arcocria ou a uma marca.

Decisão final:

- uma identidade pode possuir múltiplos vínculos;
- usuários internos podem acessar várias marcas;
- usuários externos podem acessar uma ou mais marcas autorizadas;
- permissões são contextuais;
- nunca criar contas duplicadas para a mesma pessoa sem necessidade.

## 8. Marca com unidades

No fluxo atual, unidades não são entidades separadas quando existe uma única estratégia e uma única rede social.

A arquitetura poderá incluir unidades no futuro, mas isso não entra no MVP.

## 9. Profissionais e eventos

Profissional, empresa, evento, instituição e produto são tipos de marca.

Não possuem arquitetura central diferente no MVP.

## 10. Comentários

- comentário interno: somente Arcocria;
- comentário compartilhado: Arcocria e marca;
- essa diferença é salva no banco, não apenas indicada visualmente.

## 11. Arquivar, minimizar e excluir

- `Arquivar` é a regra de negócio.
- `Minimizar` é apenas comportamento visual e não será status.
- Exclusão permanente é excepcional.
- Arquivamento preserva histórico.

## 12. Planejamento

O Planning completo não entra no MVP.

O MVP deve permitir:

- objetivo;
- contexto;
- campanha;
- datas;
- entregas;
- calendário.

Banco de ideias, moodboard e geração automática ficam para depois.

## 13. CRM, Financeiro, IA e ERP

Todos estão documentados como visão futura.

Não devem ser desenvolvidos durante o MVP.

## 14. Arquitetura técnica

Documento anterior sugeriu monorepo e diversas bibliotecas.

Decisão final para o MVP:

- aplicação Next.js única;
- arquitetura modular;
- dependências mínimas;
- sem monorepo obrigatório;
- sem microsserviços;
- adicionar bibliotecas apenas quando houver necessidade.

## 15. Status de entrega

Fluxo oficial do MVP:

```text
Planejamento
→ Produção
→ Revisão interna
→ Aguardando aprovação
→ Ajuste solicitado
→ Aprovado
→ Agendado
→ Publicado
→ Concluído
→ Arquivado
```

Nem toda entrega precisa passar por todas as etapas, mas transições devem ser controladas.

## 16. Fontes de verdade

- Arcocria OS: status, histórico, comentários, aprovações e arquivos liberados.
- WhatsApp: canal de relacionamento, não fonte oficial.
- Drive: possível origem de migração, não fonte principal do produto.
- Asana: ferramenta paralela temporária durante transição.

## Pontos ainda abertos

1. Quais cores oficiais da identidade da Arcocria serão aplicadas ao produto?
2. Quais usuários terão aprovação interna no MVP?
3. Qual marca será o primeiro piloto real?
4. Qual limite inicial de tamanho de arquivos?
5. Quais formatos terão preview no primeiro lançamento?
6. O cliente poderá baixar todos os arquivos liberados ou apenas arquivos marcados?
7. Qual prazo padrão de aprovação?
8. Quais e-mails transacionais serão enviados no MVP?
9. Qual política de retenção e backup será adotada?
10. Haverá domínio próprio desde o beta?

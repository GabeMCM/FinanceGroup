# Finanças compartilhadas

Organização de receitas e despesas com grupos, participantes e modalidades de rateio.

**Estado:** Aplicação em evolução.

## Tecnologias

TypeScript, Next.js, React, Supabase.

## Problema e abordagem

Modela a diferença entre finanças privadas e despesas compartilhadas. Grupos e participantes possuem regras de rateio, com modalidades igualitária, proporcional, percentual e individual descritas no domínio.

- Receitas, despesas e categorias.
- Grupos, participantes e itens compartilhados.
- Conexões entre usuários e dados de acerto financeiro.
- API Next.js e migrações Supabase.

Comece por `src/lib/finance.ts` para entender os contratos e cálculos. Configure `.env.example` e um projeto Supabase de desenvolvimento; consulte [implantação](docs/deploy.md) e as migrações antes de executar `npm run dev`. Não aplique migrações em bases de produção para testar o portfólio.

## Como o projeto está organizado

- [`src/lib/finance.ts`](src/lib/finance.ts)
- [`src/app/api/groups`](src/app/api/groups)
- [`supabase/migrations`](supabase/migrations)

## Exploração e execução

Dependências e comandos estão definidos em [`package.json`](package.json).

As instruções técnicas anteriores foram preservadas em [Documentação anterior](https://github.com/GabeMCM/FinanceGroup/blob/272f0a1ea3e1edb307486230310947a034e75bda/README.md). Elas podem conter referências específicas do ambiente original.

Esta apresentação foi preparada a partir de leitura estática do código. A execução, as integrações externas e os testes da aplicação não foram validados nesta revisão.

## Escopo e limitações

Endpoint de intenções do assistente normaliza solicitações; não comprova execução financeira por IA.

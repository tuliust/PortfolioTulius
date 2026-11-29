# PortfolioTulius — portfólio editorial e CMS

Site profissional de comunicação, jornalismo, estratégia e projetos em [tulius.work](https://tulius.work/). **Produto oficialmente finalizado em 29/11/2026**, por decisão do proprietário. Fase de desenvolvimento encerrada; manutenção pontual somente sob solicitação. Consulte o [termo de encerramento oficial](docs/06-governanca/ENCERRAMENTO_OFICIAL_2026-11-29.md) e a referência técnica homologada.

**Stack:** React 19, TypeScript, Vite, Tailwind CSS v4, Supabase (PostgreSQL/Auth/Storage) e Vercel. Repositório público na branch `main`.

## Documentação para manutenção

1. [Índice temático](docs/README.md) — escolha o guia adequado ao problema.
2. [Regras obrigatórias](AGENTS.md) — preservar UI, segurança, dados e publicação.
3. [Estado técnico](docs/01-projeto/ESTADO_ATUAL.md) · [arquitetura](docs/01-projeto/ARQUITETURA.md).
4. [CMS](docs/03-cms/GUIA_ADMINISTRATIVO.md) · [modelo de dados](docs/03-cms/MODELO_DE_DADOS.md) · [Supabase](docs/04-infraestrutura/SUPABASE.md) · [Vercel/SEO](docs/04-infraestrutura/VERCEL_DEPLOY_SEO.md).
5. [Configurações](docs/06-governanca/CONFIGURACOES_E_INTEGRACOES.md) · [pendências em standby](docs/06-governanca/BACKLOG_STANDBY.md) · [orientação para IA](docs/06-governanca/GUIA_USO_POR_IA.md).

## Código e desenvolvimento

| Caminho | Conteúdo |
|---|---|
| `src/components/public/` | Site público, menu, experiências |
| `src/components/admin/` | CMS, editores e autenticação |
| `src/hooks/usePortfolio.ts` | Leitura e composição do Supabase |
| `src/lib/` | RLS/cliente, persistência, helpers |
| `src/index.css` | Identidade visual e responsividade |
| `supabase/` | Migrations, seeds e testes |
| `scripts/` | SEO, QA, backups e smoke |
| `.github/workflows/` | CI e tarefas específicas |
| `docs/` | Contratos e evidências documentais |

Requer Node 24 compatível e pnpm. Configurar somente variáveis publicáveis de [.env.example](.env.example) em `.env.local` não versionado, executar `pnpm install --frozen-lockfile`, `pnpm dev`. Testar com `pnpm check` (formatação, TypeScript, testes e build).

## Estado e publicação

Versão de referência do produto: `1.0.0` (versão existente no pacote). Release GitHub estável: [v1.0.0](https://github.com/tuliust/PortfolioTulius/releases/tag/v1.0.0), publicado e verificado em 29/11/2026, tag no SHA `4f8c5a43b8efe101e0a06c8c391848f0a15b273c`. Consulte [Leia primeiro](docs/01-projeto/LEIA_PRIMEIRO_PORTFOLIOTULIUS.md) e os guias temáticos.

A Vercel publica a partir da `main`; pushes documentais também podem gerar deployment. O [estado técnico consolidado](docs/01-projeto/ESTADO_ATUAL.md) reúne os ajustes recentes e as evidências por SHA. O [guia de testes](docs/05-operacao/TESTES_E_HOMOLOGACAO.md) mantém o limite LCP mobile de 3,5 s e os resultados completos; publicação READY não equivale a P3 SUCCESS.

[Histórico organizado](docs/historico/README.md) · [Versões anteriores do índice e estado](docs/historico/consolidacao-2026-11-25/README.md). Fontes privadas históricas, dumps e backups não pertencem ao Git público. O Projeto ChatGPT usa um README de orientação para consulta aos guias vivos após substituição manual.

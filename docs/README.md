# PortfolioTulius — documentação temática

> **Navegação vigente — 10/12/2026.** Para a organização de 10/12, consultar [backup e recuperação](05-operacao/BACKUP_E_RECUPERACAO.md). A navegação temática continua pelos diretórios [projeto](01-projeto/), [design](02-design/), [CMS](03-cms/), [infraestrutura](04-infraestrutura/), [operação](05-operacao/) e [governança](06-governanca/). Relatórios datados da raiz de `docs/` e [histórico](historico/README.md) são evidências de seus cortes; não criar novos mestres redundantes. Materiais privados permanecem fora do Git público.

## Release confirmado e organização das fontes — 29/11/2026

Release estável [v1.0.0](https://github.com/tuliust/PortfolioTulius/releases/tag/v1.0.0) publicado em 29/11/2026 às 19:05:39 UTC, não draft nem pre-release, marcado latest; tag aponta ao SHA `4f8c5a43b8efe101e0a06c8c391848f0a15b273c` (commit de encerramento exclusivamente documental). [Validate #46298620882](https://github.com/tuliust/PortfolioTulius/actions/runs/46298620882) e [Export Docs #46298620873](https://github.com/tuliust/PortfolioTulius/actions/runs/46298620873) SUCCESS nesse SHA. Vercel Production READY no mesmo SHA (deployment `dpl_jkBRZbhp7GkAD7N6LEmxza6iGjqX`), domínio principal e WWW. Supabase ACTIVE_HEALTHY na consulta. Não houve nova P3 nesse SHA documental; a evidência funcional de `b3460b1` permanece distinta. A tag não deve ser movida por futuras atualizações documentais.

### Cinco guias de orientação

- [Leia primeiro — PortfolioTulius](01-projeto/LEIA_PRIMEIRO_PORTFOLIOTULIUS.md)
- [Produto e design — PortfolioTulius](02-design/PRODUTO_E_DESIGN_PORTFOLIOTULIUS.md)
- [Arquitetura e CMS — PortfolioTulius](03-cms/ARQUITETURA_E_CMS_PORTFOLIOTULIUS.md)
- [Ambientes e operação — PortfolioTulius](05-operacao/AMBIENTES_E_OPERACAO_PORTFOLIOTULIUS.md)
- [Decisões e standby — PortfolioTulius](06-governanca/DECISOES_E_STANDBY_PORTFOLIOTULIUS.md)

**Política de fontes a partir de 29/11/2026:** um único README de orientação no Projeto ChatGPT, apontando para a documentação canônica viva da main. Os cinco snapshots privados anteriores devem ser preservados fora das fontes ativas, em arquivo privado; nunca publicados integralmente no Git público. A substituição na interface do Projeto é manual, não realizada pelo GitHub. Se uma tarefa precisar de contexto editorial ou evidência privada não presente nos guias, solicitar acesso ao arquivo privado pertinente; não inferir nem publicar. Não recriar snapshots ativos por rotina.

Os guias acima são pontos de entrada, não cópias dos documentos canônicos. O mapa temático abaixo continua vigente.

## Encerramento oficial do produto — 29/11/2026

Produto oficialmente finalizado por decisão expressa do proprietário. Consulte o [termo de encerramento e notas da versão 1.0.0](06-governanca/ENCERRAMENTO_OFICIAL_2026-11-29.md), a [referência técnica](01-projeto/ESTADO_ATUAL.md) e a [matriz de testes](05-operacao/TESTES_E_HOMOLOGACAO.md). [b3460b1](https://github.com/tuliust/PortfolioTulius/commit/b3460b162f94da08a15da78a268183538cc1b022), Vercel Production READY e domínio principal/WWW vinculados ao mesmo SHA na consulta de 29/11/2026. [Validate #45931530905](https://github.com/tuliust/PortfolioTulius/actions/runs/45931530905), [P3 Lighthouse #45931530897](https://github.com/tuliust/PortfolioTulius/actions/runs/45931530897), [PDF Visual QA #45931530856](https://github.com/tuliust/PortfolioTulius/actions/runs/45931530856), [Hygiene Audit #45931530985](https://github.com/tuliust/PortfolioTulius/actions/runs/45931530985) e [Export Docs #45931530900](https://github.com/tuliust/PortfolioTulius/actions/runs/45931530900) **SUCCESS**. O gate P3 confirmou o SHA servido. Validate: 315/315 testes, 68 arquivos, formatação, TypeScript, build e smoke offline. P3: zero falhas browser; P5 público 3/3, zero mutações; P6 PASS. LCP mediano mobile 3,216 s (performance 91; amostras 3,656 / 3,216 / 3,205 s), desktop 0,953 s (99). Acessibilidade, SEO e boas práticas 100 na primeira amostra de cada dispositivo. Higiene: 26 testes de guardas e reconciliação offline do snapshot de 24/11, sem escrita nem prova de restore. A missão Work e os itens de standby permanecem registros de diagnóstico/hipóteses, não plano de execução automático.

**Atualização de 26/11/2026:** a otimização de Olá (`197a41d`) e a correção de fragmentos inválidos (`5815875`) estão homologadas nos respectivos SHAs: quatro workflows SUCCESS em cada rodada. No último, LCP mobile mediano 3,273 s/90, desktop 0,943 s/99, P3 zero falhas, 314 testes aprovados. A meta adicional de 2,5 s ainda não foi atingida. A [missão Work de performance e homologação](05-operacao/MISSAO_PERFORMANCE_E_HOMOLOGACAO_WORK.md) registra diagnóstico, metas e roteiro proposto, não execução automática. Consultar [estado atual](01-projeto/ESTADO_ATUAL.md) e [matriz](05-operacao/TESTES_E_HOMOLOGACAO.md).

**Entrada única para manutenção.** Leia primeiro as [regras obrigatórias](../AGENTS.md) e o [estado consolidado](01-projeto/ESTADO_ATUAL.md). A manutenção de 26/11/2026 consolidou Hero/Contato mobile e os seletores de fotografia de Olá no CMS (`0314101`, Production READY); Validate e P5 local SUCCESS; encerramento P3/P5 confirmado em `ca63496` (Production READY, P3/P5/Validate/Export Docs SUCCESS, P5 22/22 sem escritas, P3 zero falhas e LCP mobile mediano 3,172 s). Evidências na [matriz de testes](05-operacao/TESTES_E_HOMOLOGACAO.md). A correção técnica de 25/11 (`65b9e69`, P3 SUCCESS, LCP mobile 3,134 s) permanece como evidência datada. Standby preservado.

## Por assunto

| Necessidade | Fonte de referência |
|---|---|
| Estado do projeto | [Estado atual](01-projeto/ESTADO_ATUAL.md) |
| Componentes e dados | [Arquitetura](01-projeto/ARQUITETURA.md) |
| Cores, tipografia, identidade | [Design](02-design/IDENTIDADE_VISUAL.md) |
| Desktop, mobile e acessibilidade | [Responsividade](02-design/RESPONSIVIDADE_E_ACESSIBILIDADE.md) |
| Painel e ajustes de conteúdo | [CMS](03-cms/GUIA_ADMINISTRATIVO.md) |
| Campos, tabelas e renderer | [Modelo de dados](03-cms/MODELO_DE_DADOS.md) |
| Fotos, SVG, upload, Storage | [Mídias](03-cms/MIDIAS_E_STORAGE.md) |
| Banco, migrations, RPCs, Auth | [Supabase](04-infraestrutura/SUPABASE.md) |
| Permissões, políticas, chaves | [Segurança](04-infraestrutura/SEGURANCA_E_ACESSOS.md) |
| Domínios, publicação e SEO | [Vercel](04-infraestrutura/VERCEL_DEPLOY_SEO.md) |
| CI, Lighthouse, homologação | [Testes](05-operacao/TESTES_E_HOMOLOGACAO.md) |
| Missão de otimização e homologação no Work | [Diagnóstico e roteiro de execução](05-operacao/MISSAO_PERFORMANCE_E_HOMOLOGACAO_WORK.md) |
| Exportação PDF Desktop/Mobile, aceite e impressão | [Guia PDF](05-operacao/EXPORTACAO_PDF.md) |
| Restauração e rollback | [Backup](05-operacao/BACKUP_E_RECUPERACAO.md) |
| Identificadores e variáveis | [Configurações](06-governanca/CONFIGURACOES_E_INTEGRACOES.md) |
| Branches antigas e limpeza manual | [Referências de branches](06-governanca/BRANCHES_E_REFERENCIAS.md) |
| Encerramento oficial das Etapas 01–05 | [Termo final e validações](06-governanca/ENCERRAMENTO_CONSOLIDACAO_2026-11-11.md) |
| Como manter os guias atualizados após mudanças | [Protocolo de atualização](06-governanca/PROTOCOLO_ATUALIZACAO_DOCUMENTAL.md) |
| O que já foi decidido | [Decisões](06-governanca/DECISOES_VIGENTES.md) |
| Itens a não executar agora | [Backlog standby](06-governanca/BACKLOG_STANDBY.md) |
| Consultas por ChatGPT/Codex | [Guia para IA](06-governanca/GUIA_USO_POR_IA.md) |

## Política de leitura

Primeiro [`AGENTS.md`](../AGENTS.md), o guia temático e o código atual. Em conflitos: pedido vigente → código/serviços por SHA → CI do mesmo SHA → contratos canônicos → histórico datado. Distinguir teste sintético de escrita produtiva, deployment READY de CI verde e risco aceito de correção.

**Informações superadas em relatórios antigos:** a RPC P2 está em produção; a coluna de crédito de mídia foi removida; o staging escolhido é Supabase CLI/Docker local. Os itens do [standby](06-governanca/BACKLOG_STANDBY.md) não são ordens automáticas.

## Organização das pastas

| Pasta | Função |
|---|---|
| `01-projeto/` a `06-governanca/` | Guias canônicos por assunto; consultar antes de alterar código. |
| [`historico/`](historico/README.md) | Registros anteriores, decisões e evidências datadas; não constituem novas autorizações. |
| [`historico/consolidacao-2026-11-25/`](historico/consolidacao-2026-11-25/README.md) | Versões integrais anteriores dos pontos de entrada, preservadas por blob e SHA. |
| `baselines/`, `evidence/`, `sql/` | Referências técnicas e evidências versionadas; não executar SQL histórico automaticamente. |
| `docs/*.md` (exceto este índice) | 84 encaminhadores legados preservados por compatibilidade; não são contratos vigentes. |

Não remover os encaminhadores, evidências ou arquivos de runtime por conveniência. Os sete workflows ativos permanecem em `.github/workflows/`; os retirados estão em [histórico de workflows](historico/workflows-retirados-2026-11-11/README.md).

## Histórico e continuidade

- [Estado anterior e índice acumulado até 25/11/2026](historico/consolidacao-2026-11-25/README.md), inclusive registros de backup, Resultados, Experiências e PDF de 12–25/11.
- [Backups e recuperação](05-operacao/BACKUP_E_RECUPERACAO.md): aceite administrativo de 20/11 e verificação posterior de 21/11; restore real integral não executado.
- [Termo de encerramento da consolidação original](06-governanca/ENCERRAMENTO_CONSOLIDACAO_2026-11-11.md) e [histórico anterior](historico/README.md).

Os snapshots privados anteriores são históricos e não sincronizam com GitHub. A orientação ativa passa a ser o README único após substituição manual; seguir o [protocolo de atualização](06-governanca/PROTOCOLO_ATUALIZACAO_DOCUMENTAL.md).

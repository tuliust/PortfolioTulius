# Guia para ChatGPT, Codex e outras IAs

## Fonte única de orientação — 29/11/2026

**Política de fontes a partir de 29/11/2026:** um único README de orientação no Projeto ChatGPT, apontando para a documentação canônica viva da main. Os cinco snapshots privados anteriores devem ser preservados fora das fontes ativas, em arquivo privado; nunca publicados integralmente no Git público. A substituição na interface do Projeto é manual, não realizada pelo GitHub. Se uma tarefa precisar de contexto editorial ou evidência privada não presente nos guias, solicitar acesso ao arquivo privado pertinente; não inferir nem publicar. Não recriar snapshots ativos por rotina.

Começar por [Leia primeiro](../01-projeto/LEIA_PRIMEIRO_PORTFOLIOTULIUS.md).

## Encerramento oficial do produto — 29/11/2026

O desenvolvimento foi oficialmente encerrado por decisão do proprietário. Iniciar qualquer intervenção futura pelo [termo oficial](ENCERRAMENTO_OFICIAL_2026-11-29.md), [índice](../README.md), estado real por SHA e guia temático. Não transformar recomendações anteriores, missão Work ou standby em tarefas automáticas. Não considerar release, aceite administrativo ou deployment READY como certificação de todos os ensaios.

## Pontos de entrada após a consolidação de 25/11/2026

Começar pelo [índice temático](../README.md) e [estado atual](../01-projeto/ESTADO_ATUAL.md), com a matriz de commits recentes e limites de homologação. Os textos anteriores foram preservados integralmente no [arquivo histórico](../historico/consolidacao-2026-11-25/README.md); os encaminhadores antigos continuam no mesmo caminho. Não interpretar o arquivamento como exclusão de dependências, nova autorização ou alteração dos cinco snapshots privados.

## Leitura prioritária para PDF — após o aceite de 18/11/2026

Para demandas envolvendo o PDF, iniciar por [Exportação PDF](../05-operacao/EXPORTACAO_PDF.md), `src/lib/pdf-print-layout.ts`, `src/lib/pdf-print-launch.ts` e o smoke físico. **Desktop** imprime no iframe de referência 1440 px; **Mobile** em aba independente com documento de 390 px. Ambos já foram **aceitos pelo proprietário**. Não reabrir a homologação por causa de menções históricas a “pendente”, nem interpretar o aceite como correção do LCP Mobile, autorização de escrita no CMS ou atualização automática das cinco fontes privadas.

---

**Status:** roteiro de manutenção · **Revisão:** 11/11/2026. Complementa [`AGENTS.md`](../../AGENTS.md), sem substituí-lo.

## Procedimento antes de alterar qualquer coisa
1. Ler regras [`AGENTS.md`](../../AGENTS.md) e [índice central](../README.md).
2. Localizar **o documento temático canônico** e ler código/schema real correspondente; não usar o relatório datado mais longo como autoridade automática.
3. Identificar SHA da `main`, deployment Vercel, dados Supabase relevantes e testes realmente executados para o mesmo SHA.
4. Separar **fato de código**, **dado de produção**, **documentação histórica**, **hipótese**, **resultado CI** e **aceite do proprietário**.
5. Fazer mudanças localizadas no escopo pedido; preservar layout e conteúdo; testar e registrar diff/resultado.
6. Atualizar o guia temático certo e citar evidências, em vez de empilhar adendos nos antigos.

## Roteamento rápido
| Tarefa | Abrir |
|---|---|
| Edição de seção/campo | [CMS](../03-cms/GUIA_ADMINISTRATIVO.md) + [modelo](../03-cms/MODELO_DE_DADOS.md) |
| Layout, cor, fonte e mobile | [design](../02-design/IDENTIDADE_VISUAL.md) + [responsividade](../02-design/RESPONSIVIDADE_E_ACESSIBILIDADE.md) |
| Foto, upload, alt | [mídias](../03-cms/MIDIAS_E_STORAGE.md) |
| SQL, Auth, RPC, RLS | [Supabase](../04-infraestrutura/SUPABASE.md) + [segurança](../04-infraestrutura/SEGURANCA_E_ACESSOS.md) |
| Deploy, DNS, SEO | [Vercel](../04-infraestrutura/VERCEL_DEPLOY_SEO.md) |
| CI, QA, falha de regressão | [testes](../05-operacao/TESTES_E_HOMOLOGACAO.md) |
| Missão explicitamente solicitada de performance/QA integral | [Roteiro Work W1–W10](../05-operacao/MISSAO_PERFORMANCE_E_HOMOLOGACAO_WORK.md); revalidar SHA, limites e autorização antes de agir |
| Recuperação de dados | [backup](../05-operacao/BACKUP_E_RECUPERACAO.md) |
| Retomar pendência antiga | [standby](BACKLOG_STANDBY.md) + [decisões](DECISOES_VIGENTES.md) |

## Incompatibilidades de relatórios anteriores já resolvidas
A RPC `save_section_block_atomic` **está instalada**; `media_assets.credit` **já não existe**; o staging aprovado é **local sintético**. P3 do SHA original teve FAILURE no budget mobile, embora o site já tenha sido aceito pelo proprietário. Não reabrir P0–P6 automaticamente.

Nunca copiar fontes privadas do Projeto ChatGPT, tokens, segredos, dumps, hashes privados de objetos ou arquivos de fonte para o repositório público. O inventário pré-consolidação está [preservado](../historico/preconsolidacao-2026-11-11/ESTADO_PRE_CONSOLIDACAO.md).

## Estado após Etapa 05 — 11/11/2026

- **Somente `main`**: as duas branches `fix/*` antigas foram excluídas e o GitHub confirma ausência.
- **Exatamente 5 fontes privadas consolidadas** são as Fontes de projeto; 8 originais não constam mais como Fontes ativas.
- Etapas de documentação **01–05 encerradas**, sem mudanças de aplicação; o [termo final](ENCERRAMENTO_CONSOLIDACAO_2026-11-11.md) registra CI PASS/FAILURE por SHA e a falha P5 read-only ainda sem diagnóstico.
- Não executar o standby por inferência.

## Atualização obrigatória após mudanças futuras

Antes de encerrar qualquer implementação, ajuste de padrão, alteração de CMS, configuração ou infraestrutura **efetivamente executada**, seguir o [protocolo permanente de atualização documental](PROTOCOLO_ATUALIZACAO_DOCUMENTAL.md): comparar SHA e comportamento real, atualizar os guias canônicos afetados, conferir links e CI, registrar evidência e incluir a documentação no mesmo commit funcional quando viável. Mudanças externas exigem commit documental separado. Fontes privadas do Projeto ChatGPT não sincronizam automaticamente; quando precisarem de revisão, explicitar a substituição manual. Não atualizar documentos como se uma proposta não executada estivesse publicada.

## Figma Make — não tratar como ferramenta operacional

As instruções de bootstrap `guidelines.md` e a auditoria antiga de `plans/` foram [arquivadas em 11/11/2026](../historico/figma-make-2026-11-11/README.md). A configuração Supabase autogerada `utils/supabase/info.tsx` foi retirada. Para qualquer mudança futura, ler o código e os guias canônicos, **não** reproduzir `figma make verify-*` ou antigas instruções de integração. Referências ao Figma como ferramenta profissional no currículo permanecem válidas e não devem ser removidas por higiene.

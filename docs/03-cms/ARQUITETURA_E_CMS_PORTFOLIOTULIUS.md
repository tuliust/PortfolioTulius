# Arquitetura e CMS — PortfolioTulius

**Guia de orientação — 29/11/2026.** Este arquivo substitui a função de consulta temática do snapshot privado homônimo, não sua reprodução integral. Os contratos canônicos vinculados e o estado efetivo por SHA prevalecem.

React 19, TypeScript, Vite, Tailwind CSS v4, Supabase (PostgreSQL, PostgREST, Auth, Storage, RLS e RPCs) e Vercel. O conteúdo editorial é compartilhado entre composições por placements; não duplicar dados por dispositivo. A arquitetura efetiva, os campos e os contratos de escrita são documentados nos guias abaixo.

## Referências canônicas

- [Arquitetura e arquivos](../01-projeto/ARQUITETURA.md)
- [Modelo CMS → banco → renderer](MODELO_DE_DADOS.md)
- [Operação administrativa](GUIA_ADMINISTRATIVO.md)
- [Biblioteca de mídias, enquadramento, alt e vídeo](MIDIAS_E_STORAGE.md)
- [Supabase](../04-infraestrutura/SUPABASE.md), [segurança](../04-infraestrutura/SEGURANCA_E_ACESSOS.md), [SEO](../04-infraestrutura/VERCEL_DEPLOY_SEO.md)
- [PDF](../05-operacao/EXPORTACAO_PDF.md), [testes](../05-operacao/TESTES_E_HOMOLOGACAO.md).

## Invariantes de manutenção

Ler `src/components/public/`, `src/components/admin/`, `src/hooks/usePortfolio.ts`, `src/lib/` e os contratos relevantes antes de alterar. Fonte canônica de projetos de Experiências: `experienceProjects[]` no bloco A publicado; ID estável, flags de visibilidade independentes, legenda e texto independentes, trajetória em `career_experiences.description`. Não promover fallback legado em erro de leitura produtiva. Resultados: manter arrays e flags por categoria/visão geral. RPC P2 composta com controle de concorrência e guarda administrativa; fallback somente no caso de ausência específica da RPC, não em falhas genéricas. Não confundir atomicidade por bloco com transação conjunta A/B ou com Storage. Não alterar schema, políticas, Auth, migrations, mídias ou conteúdo sem autorização específica. Homologar alterações pertinentes com fixtures sintéticas e evidências por SHA.

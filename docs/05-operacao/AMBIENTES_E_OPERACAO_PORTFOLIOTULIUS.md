# Ambientes e operação — PortfolioTulius

**Guia de orientação — 29/11/2026.** Este arquivo substitui a função de consulta temática do snapshot privado homônimo, não sua reprodução integral. Os contratos canônicos vinculados e o estado efetivo por SHA prevalecem.

## Roteiro de consulta

- [Regras e comandos](../../AGENTS.md), [README do repositório](../../README.md), [estado atual](../01-projeto/ESTADO_ATUAL.md).
- [Supabase, migrations, dados e ambientes](../04-infraestrutura/SUPABASE.md).
- [Vercel, domínios, deploy e SEO](../04-infraestrutura/VERCEL_DEPLOY_SEO.md).
- [Configurações e integrações](../06-governanca/CONFIGURACOES_E_INTEGRACOES.md), [segurança e acessos](../04-infraestrutura/SEGURANCA_E_ACESSOS.md).
- [Testes, CI e homologação](TESTES_E_HOMOLOGACAO.md), [backup e recuperação](BACKUP_E_RECUPERACAO.md), [PDF](EXPORTACAO_PDF.md).
- [Branches](../06-governanca/BRANCHES_E_REFERENCIAS.md), [standby](../06-governanca/BACKLOG_STANDBY.md).

## Operação segura

GitHub `main` exclusivamente, Vercel vinculada ao Git; alterações documentais podem gerar deployment automático. Conferir SHA, diff, CI e domínio. Não executar deploy manual, alteração de configuração, force-push, limpeza destrutiva, criação de branch/PR ou mudança de dados por inferência. Ensaios de banco somente Supabase CLI + Docker local com `seed.local.synthetic.sql`, sem dados reais. Não ler/publicar segredos. Limite LCP mobile vigente 3,5 s (mediana de três); a meta adicional 2,5 s/95 e variabilidade são distintos. Inventário de catálogo/Storage não equivale a backup; ver data e escopo. Não inferir restore a partir de hash, teste sintético ou auditoria estática. Preservar os backups e originais privados fora do Git público; o histórico local/Drive, manifestos e evidências privadas não devem ser copiados. A organização do checkout anterior não é ordem de repetição. Verificar estado real quando houver nova demanda.

Release e referência de encerramento: [v1.0.0](https://github.com/tuliust/PortfolioTulius/releases/tag/v1.0.0); [termo oficial](../06-governanca/ENCERRAMENTO_OFICIAL_2026-11-29.md).

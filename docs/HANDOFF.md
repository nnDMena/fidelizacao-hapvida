# HANDOFF — Fidelização Rede Credenciada (Hapvida NDI)

Use este arquivo junto com `docs/AJUSTES_E_ERROS.md` para sincronizar o contexto entre o **Antigravity (PC pessoal)** e o **Claude Desktop `</>` (PC da empresa)** via Git.

---

## Estado Atual (14/12/2026)

- **Regra de controle:** `index.html` e `monitor.html` só são alterados sob pedido explícito do usuário.
- **Status:** Sistema **ONLINE em produção**, conectado ao Supabase (`fqetzdaansqgbgvavrrg.supabase.co`).
- **Arquivo oficial do painel:** `index.html` (9.625 linhas) — versão `2026.12.07-1`.
- **Arquivo oficial do monitor:** `monitor.html` (2.106 linhas) — versão esperada `2026.12.07-1`.
- **Duplicados/backups ignorados no `.gitignore`:** `indexv2.html`, `monitorv2.html`, `*.bak`, `index_backup.html`, `dump.html`, `favicon.b64`, `backups/`.
- **Git:** Conectado ao repositório `https://github.com/nnDMena/fidelizacao-hapvida.git` (branch `main`, **público** — nunca commitar dados sensíveis ou apresentações internas em `docs/`). `index.html` e `monitor.html` locais estão idênticos ao `origin/main`.

## Última Atualização
- **Data:** 14/12/2026
- **Ambiente:** Antigravity (Pessoal)
- **Resumo:** Estrutura de memória compartilhada criada (`CLAUDE.md`, `AGENTS.md`, `.gitignore`, `docs/ARCHITECTURE.md`, `docs/AJUSTES_E_ERROS.md`, `docs/HANDOFF.md`). Código de produção 100% intacto.

## Próximos Passos
1. [ ] Clonar `nnDMena/fidelizacao-hapvida` no PC da empresa (`git clone`) e abrir a pasta no Claude Desktop (`</>`).
2. [ ] Confirmar se algum link publicado ainda depende de `indexv2.html`/`monitorv2.html` (se sim, remover essas duas linhas do `.gitignore`).

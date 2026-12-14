# AGENTS.md — Fidelização Rede Credenciada (Hapvida NDI)

Este arquivo orienta o **Antigravity** (e demais agentes compatíveis) ao abrir este projeto, mantendo o **mesmo protocolo do `CLAUDE.md`** usado no Claude Desktop da empresa.

> **ATENÇÃO — SISTEMA EM PRODUÇÃO (ONLINE):** conectado ao Supabase da Rede Credenciada (`fqetzdaansqgbgvavrrg.supabase.co`).

## 0. REGRA MÁXIMA DE CONTROLE (OBRIGATÓRIA)
- **NUNCA altere `index.html` ou `monitor.html` por conta própria.**
- Só modifique código quando o usuário **pedir explicitamente** um ajuste.
- **Antes de propor ou aplicar qualquer ajuste**, leia obrigatoriamente:
  1. `docs/AJUSTES_E_ERROS.md` *(todos os ajustes, erros e dores registrados tanto no Claude quanto no Antigravity)*
  2. `docs/HANDOFF.md` *(estado atual vindo do último `git pull`)*
  3. `docs/ARCHITECTURE.md` *(mapa de linhas, funções e Supabase)*
- **Após concluir qualquer ajuste pedido pelo usuário** (para que apareça documentado quando ele subir no Git e abrir no Claude):
  - Adicione uma entrada no topo da seção de histórico de `docs/AJUSTES_E_ERROS.md` com origem `Antigravity (Pessoal)`, detalhando: pedido, arquivos/linhas alterados, erros ocorridos + causa raiz + solução, e novas dores/armadilhas descobertas.
  - Atualize `docs/HANDOFF.md` com o estado atual e próximos passos.

## Regras Técnicas Compartilhadas
Siga integralmente todas as regras definidas em `CLAUDE.md`:
- Evite ler as linhas 9 e 63 de `index.html` (~114 KB de Base64). Faça leituras e edições cirúrgicas consultando `docs/ARCHITECTURE.md`.
- Isolamento 100% da Rede Própria (`hapvida_fidelizacao_*_v4` e `canal_casos_ativos`).
- Manter `VERSAO_SISTEMA_MONITOR` (`index.html`) e `VERSAO_ATUAL_ESPERADA` (`monitor.html`) sincronizados em novas versões.
- Preservar migração de cache legado (`v1–v3`), prévia de carga (`modal-previa-carga`), filas de gestão médica e fuso de Brasília.

# CLAUDE.md — Fidelização Rede Credenciada (Hapvida NDI)

Este arquivo orienta o **Claude Code (`</>`)** neste projeto.

> **ATENÇÃO — SISTEMA EM PRODUÇÃO (ONLINE):** este projeto está conectado em produção ao Supabase da Rede Credenciada (`fqetzdaansqgbgvavrrg.supabase.co`).

## 0. REGRA MÁXIMA DE CONTROLE (OBRIGATÓRIA)
- **NUNCA altere `index.html` ou `monitor.html` por conta própria.**
- Só edite arquivos de código quando o usuário **pedir explicitamente** um ajuste.
- Antes de qualquer ajuste pedido, **leia obrigatoriamente**:
  1. `docs/AJUSTES_E_ERROS.md` *(ajustes anteriores, erros que já aconteceram e dores conhecidas nos dois sistemas)*
  2. `docs/HANDOFF.md` *(estado atual e último ponto de parada)*
  3. `docs/ARCHITECTURE.md` *(mapa de linhas, funções e Supabase)*
- **Após concluir qualquer ajuste pedido pelo usuário**, antes dele subir para o Git, **registre sempre** em `docs/AJUSTES_E_ERROS.md` e atualize `docs/HANDOFF.md`:
  - Origem: `Claude (Empresa)`
  - O que o usuário pediu e o que foi alterado (arquivo + funções/linhas)
  - Erros encontrados no caminho (causa raiz e o que resolveu)
  - Dores / cuidados novos descobertos (para o Antigravity não cair no mesmo erro depois)

## 1. Arquivos oficiais vs. duplicados/legados
- **Oficiais:**
  - `index.html` — Painel Operacional principal (~9.625 linhas, single-file HTML/CSS/JS).
  - `monitor.html` — Monitor do Sistema / Auditoria / Report 1h (~2.106 linhas).
  - `favicon.png`, `logo.jpg`, `Apresentacao_Arquitetura_Esteira_Fidelizacao_Hapvida_NDI.pdf` / `.docx`.
- **NÃO editar por engano (ignorados no `.gitignore`):**
  - `indexv2.html`, `monitorv2.html` (cópias idênticas — só atualizar se o usuário confirmar que ainda publica por esses nomes).
  - `index.html.bak`, `index_backup.html`, `dump.html`, `favicon.b64`, `backups/`.

## 2. Regra de ouro para economia de contexto no Claude
- **`index.html` tem ~9.625 linhas e DUAS linhas gigantes de Base64:**
  - **Linha 9:** favicon PNG Base64 (~36 KB)
  - **Linha 63:** logo JPEG Base64 (~78 KB)
- Só essas duas linhas consomem **~114 KB (~30.000 tokens)**.
- **NUNCA** leia o `index.html` inteiro de uma vez nem inclua as linhas 9 e 63 ao inspecionar código. Consulte `docs/ARCHITECTURE.md`, leia apenas o intervalo da função necessária e faça **edições cirúrgicas**.

## 3. Regras críticas do projeto (NÃO quebrar)
1. **Isolamento total da Rede Própria:**
   - Este projeto é da **Rede Credenciada** e é **100% separado** da Rede Própria (`fidelizacao-rede-propria`).
   - Prefixo de storage aqui: `hapvida_fidelizacao_*_v4` / `hapvida_*`.
   - Canais Realtime: `canal_casos_ativos`, `canal_cofre_casos`, `canal_cofre_logs`, `canal_presenca_operadores`.
2. **Sincronia de versão (`index.html` ↔ `monitor.html`):**
   - Ao subir uma nova versão solicitada pelo usuário, alinhe `VERSAO_SISTEMA_MONITOR` (`index.html` ~L2716) e `VERSAO_ATUAL_ESPERADA` (`monitor.html` ~L401).
3. **Proteção de dados em produção:**
   - Preservar detecção/backup de cache legado (`CHAVES_CACHE_LEGADAS` v1–v3, `#legacy-cache-banner`).
   - Preservar prévia de carga (`modal-previa-carga`) e imutabilidade dos logs (`cofre_logs`).
   - Preservar fuso de **Brasília** em todas as datas de negócio.
   - Preservar as 4 filas de gestão médica (`rubens_consenso`, `rubens_onco`, `rubens_criticos`, `rubens_junta`) e seus fluxos específicos.
4. **Segurança:**
   - Nunca inserir `service_role` key do Supabase no front-end nem colar credenciais sensíveis em documentos.

## 4. Documentos compartilhados (Antigravity ↔ Claude)
- `AGENTS.md` — Mesmo protocolo lido automaticamente pelo Antigravity no PC pessoal.
- `docs/AJUSTES_E_ERROS.md` — Memória viva de ajustes, erros, causas raiz e dores.
- `docs/HANDOFF.md` — Estado atual para passagem de bastão no Git.
- `docs/ARCHITECTURE.md` — Mapa técnico de linhas, telas, funções e banco.

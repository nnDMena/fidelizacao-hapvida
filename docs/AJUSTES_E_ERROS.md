# Ajustes, Erros e Dores — Fidelização Rede Credenciada (Online)

> **Propósito:** Memória viva compartilhada entre **Antigravity (PC pessoal)** e **Claude Desktop `</>` (PC da empresa)** via Git.  
> Sempre leia este arquivo **antes** de mexer no sistema e registre uma nova entrada **após** cada ajuste solicitado pelo usuário.

---

## 1. Dores, Armadilhas e Cuidados Conhecidos (LEIA ANTES DE EDITAR)

1. **Nunca mexer no `index.html` sem pedido explícito:** sistema está **online em produção** (`fqetzdaansqgbgvavrrg.supabase.co`). Toda alteração deve ser solicitada explicitamente pelo usuário e feita de forma cirúrgica.
2. **Armadilha de tokens/contexto — linhas 9 e 63 de `index.html`:** contêm imagens Base64 de ~36 KB (L9) e ~78 KB (L63) — ~114 KB (~30.000 tokens) em apenas duas linhas. Nunca leia o arquivo inteiro nem inclua essas linhas sem necessidade.
3. **Duplicados e backups na pasta local:** `indexv2.html`, `monitorv2.html`, `index.html.bak`, `index_backup.html`, `dump.html` e `backups/` estão no `.gitignore` para não confundir o agente. Só mexer em `indexv2.html`/`monitorv2.html` se o usuário confirmar que algum link em produção ainda aponta para eles.
4. **Isolamento obrigatório da Rede Própria:** nunca misturar credenciais Supabase, canais Realtime ou chaves `localStorage` com `fidelizacao-rede-propria`.
5. **Cache legado de navegadores (`v1`, `v2`, `v3` -> `v4`):** operadores antigos podem ter dados locais em `CHAVES_CACHE_LEGADAS` (L1828). Não remover `#legacy-cache-banner` nem as rotinas de backup/descarte seguro (`detectarPendenciasCacheLegado`, `baixarBackupCacheLegado`).
6. **Rótulo vs. ID da fila `rubens_consenso`:** internamente o ID da aba é `rubens_consenso`, mas na interface e no Monitor o rótulo exibido é **"Imunobiológico"** (não confundir ao dar manutenção nas 4 filas de gestão médica: `rubens_consenso`, `rubens_onco`, `rubens_criticos`, `rubens_junta`).
7. **Textos espúrios de finalização e campos monetários:** manter `isTextoNaoFinalizado` / `limparTextosNaoFinalizados` e lembrar que aqui existe o campo `VALOR PACOTE` em `CAMPOS_MOEDA_OPERADOR_ESQUERDA` (que não existe igual na Rede Própria).
8. **Versão dessincronizada no Monitor:** ao alterar `VERSAO_SISTEMA_MONITOR` em `index.html` (L2716), atualizar também `VERSAO_ATUAL_ESPERADA` em `monitor.html` (L401), senão o Monitor acusa todos os operadores como desatualizados.
9. **Fuso horário (Brasília):** usar sempre `getHojeBrasiliaISO()` / `getHojeBrasiliaStr()`, nunca `toISOString().slice(0, 10)` diretamente.

---

## 2. Histórico de Ajustes, Erros e Soluções (mais recente no topo)

### [2026-12-14] — Antigravity (Pessoal)
- **Pedido do usuário:** Preparar o projeto para trabalhar sincronizado entre Antigravity (pessoal) e Claude Desktop `</>` (empresa) via Git, sem alterar o `index.html`, mantendo registro contínuo de ajustes, erros e dores.
- **Alterado:** Criados `CLAUDE.md`, `AGENTS.md`, `.gitignore`, `docs/ARCHITECTURE.md`, `docs/HANDOFF.md` e `docs/AJUSTES_E_ERROS.md`. **Nenhum arquivo de produção (`index.html`, `monitor.html`) foi modificado.**
- **Erros encontrados:** `git` não estava instalado no PC pessoal; resolvido instalando Git 2.56 via `winget` e conectando ao histórico existente do GitHub (`origin/main`) sem alterar `index.html` nem `monitor.html`.
- **Dor / aprendizado registrado:** As linhas 9 e 63 do `index.html` têm ~114 KB de Base64 embutido; além disso, como este repositório é **público**, apresentações internas (`*.pdf`/`*.docx`) foram adicionadas ao `.gitignore` e nunca devem subir.
- **Próximo ponto de atenção:** Clonar no PC da empresa (Claude Desktop `</>`) e validar se o deploy em produção usa apenas `index.html`/`monitor.html` ou também `indexv2.html`/`monitorv2.html`.

---

## Template para novas entradas (copiar para o topo da Seção 2)

```markdown
### [AAAA-MM-DD HH:MM] — [Claude (Empresa) | Antigravity (Pessoal)]
- **Pedido do usuário:** (resumo objetivo do ajuste ou problema relatado)
- **Alterado:** (arquivos e funções/linhas tocadas — ou "sem alteração de código")
- **Erros encontrados & causa raiz:** (se houve erro, bug ou comportamento inesperado e o porquê)
- **Como foi resolvido:** (solução aplicada e como foi validada)
- **Dor / cuidado para o futuro:** (o que NÃO fazer ou ponto frágil descoberto — se for recorrente, adicionar também na Seção 1)
```

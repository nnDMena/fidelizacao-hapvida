# Arquitetura — Fidelização Rede Credenciada (Hapvida NDI)

> **Projeto:** Painel Operacional e Monitor de Fidelização — Rede Credenciada (Hapvida NDI — **Online / Produção**)  
> **Arquitetura:** Single-File Web Apps (HTML5 + Tailwind CSS via CDN + JavaScript Vanilla + Supabase JS v2 + SheetJS/XLSX)  
> **Versão mapeada:** `2026.12.07-1` (referência de linhas em 14/12/2026)

---

## 1. Inventário de Arquivos

| Arquivo | Papel | Tamanho aprox. | Editar? |
| :--- | :--- | :--- | :--- |
| `index.html` | **Aplicação principal (Produção)** — Painel Operacional Rede Credenciada | 9.625 linhas (~642 KB) | **Sim (Oficial)** |
| `monitor.html` | **Monitor do Sistema (Produção)** — Presença, saúde do banco, auditoria e Report 1h | 2.106 linhas (~101 KB) | **Sim (Oficial)** |
| `indexv2.html` / `monitorv2.html` | Cópias atualmente idênticas (hash igual) a `index.html` / `monitor.html` | 642 KB / 101 KB | **Só se usado no deploy** |
| `favicon.png`, `logo.jpg` | Assets visuais do projeto | 27 KB / 59 KB | Assets |
| `Apresentacao_Arquitetura_Esteira_Fidelizacao_Hapvida_NDI.pdf` / `.docx` | Material de apresentação da arquitetura | 447 KB / 4 KB | Referência |
| `index.html.bak`, `index_backup.html`, `dump.html`, `favicon.b64`, `backups/` | Backups / arquivos legados | — | **Não** |

### Alerta de Assets Base64 Embutidos no `index.html`
Evite ler estas duas linhas sem necessidade (~114 KB totais):
- **Linha 9:** `<link rel="icon" type="image/png" href="data:image/png;base64,...">` (~36.062 chars)
- **Linha 63:** `<img src="data:image/jpeg;base64,...">` (~78.605 chars)

---

## 2. Dependências Externas (CDN)

- **Tailwind CSS:** `https://cdn.tailwindcss.com`
- **Supabase JS v2:** `https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2`
- **SheetJS (XLSX) — apenas `index.html`:** `https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`
- **Font Awesome:** v6.4.0 (`index.html`) / v6.5.2 (`monitor.html`)
- **Google Fonts (`index.html`):** `Plus Jakarta Sans`

---

## 3. Banco de Dados (Supabase) e Armazenamento Local

### 3.1 Projeto Supabase (Produção — Rede Credenciada)
- **URL:** `https://fqetzdaansqgbgvavrrg.supabase.co`
- **Configuração no código:**
  - `index.html`: `DEFAULT_SUPABASE_CONFIG` (L1777–L1780)
  - `monitor.html`: `SUPABASE_CONFIG` (L413–L416)
- **Tabelas utilizadas:**
  - `casos_ativos` — fila ativa em tratativa (`cd_usuario`, `dados` JSONB, `updated_at`)
  - `cofre_casos` — histórico/cofre de finalizados, snapshots por senha e controle remoto de sessão (`SENHA_CONTROLE_SESSAO_SISTEMA`)
  - `cofre_logs` — histórico imutável de andamentos (`cd_usuario`, `itens` JSONB, `updated_at`)

### 3.2 Canais Realtime
- `index.html`: `canal_casos_ativos`, `canal_cofre_casos`, `canal_cofre_logs`, `canal_presenca_operadores`
- `monitor.html`: `canal_presenca_operadores`, `monitor_casos_ativos`, `monitor_cofre_casos`, `monitor_cofre_logs`

### 3.3 Chaves de `localStorage` / `sessionStorage`
- Atuais (`v4`):
  - `STORAGE_KEY`: `hapvida_fidelizacao_ativa_v4`
  - `HISTORY_KEY`: `hapvida_fidelizacao_hist_v4`
  - `VAULT_CASES_KEY`: `hapvida_fidelizacao_vault_cases_v4`
  - `SUPABASE_CONFIG_KEY`: `hapvida_supabase_config_v1`
  - Operador: `hapvida_operador_ativo`
  - Sessão (`sessionStorage`): `hapvida_sessao_autenticada`, `hapvida_sessao_login_ts`, `hapvida_ultimo_relogin_aplicado_ts`
  - Monitor: `hapvida_monitor_auth_v1`, `hapvida_monitor_report_1h_*`
- Legadas (monitoradas para migração segura em `CHAVES_CACHE_LEGADAS`, L1828):
  - `hapvida_fidelizacao_{ativa|hist|vault_cases}_v1` até `v3`

---

## 4. Mapa do `index.html` (9.625 linhas)

### 4.1 Estrutura HTML (L1–L1430)
| Linhas | Bloco / ID | Descrição |
| :--- | :--- | :--- |
| L1–L28 | `<head>` + CDNs + `<style>` | **L9 contém Base64 (36 KB)**. CDNs e estilos customizados |
| L29–L218 | Header / Banners / Navegação | `#cloud-status-banner` (L32), `#legacy-cache-banner` (L43), **L63 contém logo Base64 (78 KB)**, `#containerAbasDrRubens` (L91), `#containerBotoesAdmin` (L140) |
| L219–L301 | `#screen-main` + Barra KPIs | `#pill-kpi-total` (L256), `#pill-kpi-critico` (L260), `#pill-kpi-atencao` (L264), `#pill-kpi-regular` (L268), `#pill-kpi-sem-responsavel` (L272) |
| L302–L337 | `#view-kanban` | Visão Kanban |
| L338–L357 | `#view-lista` | Visão tabela/lista |
| L358–L360 | `#view-fichas` | Visão fichas |
| L361–L463 | `#view-finalizados` | Finalizados (com filtros de data e equipe) |
| L464–L569 | `#view-historico` | Histórico / Cofre com `#paginacao-historico` (L560) |
| L570–L774 | Filas de Gestão Médica | `#view-rubens_consenso` (L570 — rótulo *Imunobiológico*), `#view-rubens_onco` (L615 — *Oncológicos*), `#view-rubens_criticos` (L659 — *Casos Críticos*), `#view-rubens_junta` (L700 — *Junta Médica*) |
| L775–L1211 | `#screen-case-detail` | Detalhe completo da ficha + `#singleTimelineContainer` (L1201) |
| L1212–L1289 | `#modal-previa-carga` | Prévia detalhada antes da carga completa de planilha |
| L1290–L1335 | `#modal-operador` | Login/seleção de operador e senha |
| L1336–L1430 | `#modal-nuvem` | Configuração e teste Supabase |

### 4.2 Mapa do JavaScript (`<script>` L1431–L9611)

| Linhas | Módulo / Responsabilidade | Principais Funções / Constantes |
| :--- | :--- | :--- |
| L1431–L1615 | **Perfis, Operadores e Login** | `SENHA_MESTRE`, `LISTA_EQUIPE_TECNICA`, `LISTA_ADMINISTRATIVO`, `OPERADORES_DESENVOLVEDOR`, `OPERADORES_GESTAO`, `popularSelectOperadores`, `abrirModalOperador`, `confirmarOperadorSelecionado` |
| L1616–L1772 | **Permissões (RBAC)** | `isOperadorAdmin`, `isPerfilDesenvolvedor`, `isDrRubens`, `isDrVinicius`, `isDraTalita`, `isPerfilGestao`, `isPainelGestaoMedica`, `obterPerfilOperador`, `podeAcessarMonitor`, `atualizarPermissoesOperador` |
| L1774–L1989 | **Supabase Config, Storage e Migração Cache Legado** | `DEFAULT_SUPABASE_CONFIG` (L1777), `CHAVES_CACHE_LEGADAS` (L1828), `detectarPendenciasCacheLegado`, `baixarBackupCacheLegado`, `descartarCacheLegadoConfirmado`, `gravarCacheCasosLocais` |
| L1990–L2149 | **Resiliência Nuvem (Retry e Lotes)** | `descreverErroNuvem`, `executarComRetryNuvem`, `upsertEmLotesNuvem`, `deleteEmLotesNuvem`, `enviarLogsEmLoteControlado` |
| L2150–L2460 | **Cofre, Paginação e Consulta Histórica** | `consultarPaginas`, `carregarCofreRecente`, `garantirIndiceCofre`, `consultarHistoricoFicha`, `paginaHistorico`, `mudarPaginaCofre` |
| L2461–L2864 | **Supabase Init, Carga Inicial e Realtime** | `initSupabase`, `testarConexaoSupabase`, `carregarDadosIniciaisNuvem`, `VERSAO_SISTEMA_MONITOR` (L2716), `iniciarOuvintesTempoReal`, `agendarAtualizarPresencaOperador` |
| L2865–L3373 | **Identidade de Casos, Snapshots por Senha/Procedimento** | `obterIdUnicoCaso`, `obterChaveNuvemCaso`, `hidratarCasosAtivosPorSenhaNuvem`, `CAMPOS_MOEDA_OPERADOR_ESQUERDA` (inclui `VALOR PACOTE`), `extrairSnapshotPorSenha`, `aplicarDadosOperadorDeOrigem`, `aplicarHistoricoMesmaSenhaNaFicha`, `aplicarHistoricoMesmoProcedimentoNaFicha` |
| L3374–L3618 | **Inteligência de Contatos de Solicitantes** | `limparPrefixoSolicitante`, `ehSolicitanteGenerico`, `registrarContatoSolicitante`, `buscarContatosSolicitanteNuvem`, `aoMudarSolicitante` |
| L3619–L3816 | **Sincronização Nuvem e Log Imutável** | `syncToVault`, `sincronizarCasoComNuvem`, `persistirItensLogNuvem`, `addImmutableLog`, `saveState` |
| L3817–L3931 | **Ações Administrativas (Senha Mestre)** | `solicitarSubirPlanilha`, `solicitarAdicionarCasos`, `solicitarRestaurarBase`, `verificarSenhaEExecutar`, `executarLimparFila`, `executarZerarCofreHistorico` |
| L3932–L4195 | **Datas (Brasília) e Normalização de Gerentes/Equipe** | `getHojeBrasiliaStr`, `getHojeBrasiliaISO`, `LISTA_GERENTES_MEDICOS_OFICIAL` (L4044), `resolverNomeGerente`, `resolverNomeOperador` |
| L4196–L5787 | **Importação/Exportação de Planilhas e Prévia de Carga** | `repararMatrizSeNecessario`, `DICIONARIO_COLUNAS` (L4241), `executarSubirPlanilha` (L4436), `abrirModalPreviaCarga` (L5469), `confirmarPreviaCargaCompleta` (L5560), `exportarPlanilhaBaseHistorico` (L5591), `executarRestaurarBase` (L5705) |
| L5788–L6594 | **Navegação, Filas de Gestão Médica e Filtros** | `setView` (L5800), `isCasoImunobiologico` (L5953), `isCasoAusenciaConsenso` (L5986), `isCasoOncologia` (L5990), `isCasoJuntaMedica` (L6029), `concluirJuntaMedica` (L6123), `concluirOncologia` (L6189), `reabrirOncologia` (L6224), `concluirConsenso` (L6255), `getFilteredCases` (L6565) |
| L6595–L7192 | **Regras da Ficha (Sinal, Demanda, Auton/Dias Úteis)** | `selecionarCorSinal`, `trocarGerenteMedicoCaso`, `assumirCasoEuMesmo`, `aoMudarTipoDemanda`, `obterFeriadosNacionaisBR`, `calcularDiferencaDiasAuton`, `atualizarUIAutonCaso` |
| L7193–L7734 | **Tela de Detalhe e Timeline** | `openCaseDetail` (L7193), `closeCaseDetail`, `obterLogsCompletosBeneficiario`, `renderSingleTimeline` (L7646), `registrarAndamentoImutavel` (L7715) |
| L7735–L8167 | **Formatação, WhatsApp/Telefone, Auto-Save e Conclusão** | `formatarMoedaInput`, `mascararNomeBeneficiario`, `abrirWhatsPessoal`, `autoSalvarProfissionais`, `executarSalvarProfissionaisAgora`, `aoMudarDesfecho`, `singleConcluirCasoOK` (L8036) |
| L8168–L8494 | **Exportação de Texto / Cópia em Lote** | `formatarTextoFichaCaso`, `copiarFichaCasoAtual`, `copiarTodosCasosOncologicos`, `copiarTodosCasosImunobiologicos`, `copiarTodosCasosJuntaMedica` |
| L8495–L9240 | **Renderização Principal (Kanban/Lista/Fichas/Gestão)** | `render` (L8495), `buildCard` (L8594) |
| L9241–L9611 | **Deep-link, Controle Remoto de Sessão e Auto-Update** | `verificarCasoNaURL`, `aplicarOrdemDerrubarSessao`, `forcarReloginTodosSistema`, `consultarAssinaturaVersaoPagina`, `atualizarSistemaInteligente` |

---

## 5. Mapa do `monitor.html` (2.106 linhas)

| Linhas | Módulo / Responsabilidade | Principais Funções / Constantes |
| :--- | :--- | :--- |
| L22–L396 | **HTML (Gate, Dashboard, Auditoria Completa)** | `#gate-screen` (L22), `#monitor-app` (L72), `#sec-auditoria-completa` (L201) |
| L397–L481 | **Configuração e Acesso Restrito** | `VERSAO_ATUAL_ESPERADA` (L401), `OPERADORES_AUTORIZADOS`, `OPERADORES_AUDITORIA_COMPLETA`, `SUPABASE_CONFIG` (L413), `LABELS_ABAS` (L418), `HORAS_REPORT_FIXAS` (9–18h exceto 12h) |
| L550–L694 | **Gate, Conexão Supabase e Carga Paginada** | `inicializarGate`, `conectarSupabase`, `buscarTabelaPaginada`, `carregarDadosHoje` |
| L695–L810 | **Realtime e Presença de Operadores** | `iniciarRealtime`, `processarEstadoPresenca` |
| L811–L1195 | **Análise de Saúde do Banco e Versão Antiga** | `construirIndiceCasos`, `extrairEventosHoje`, `analisarSaudeBanco` (L887), `detectarOperadoresAntigaBanco` |
| L1196–L1518 | **Resumo de Filas e Report Automático de 1h** | `calcularResumoFilasAgora`, `registrarSnapshotHora`, `iniciarRelogioReport1h`, `renderReportFilas`, `copiarReportTexto` |
| L1519–L2104 | **Renderização KPIs, Auditoria, Produtividade e Timeline** | `renderTudo`, `atualizarKPIs`, `renderOnline`, `renderSaudeBanco`, `renderAuditoriaCompleta` (L1756), `copiarAuditoriaTexto`, `renderProdutividade`, `renderTimeline` |

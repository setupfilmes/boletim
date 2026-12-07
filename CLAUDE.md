# CLAUDE.md — Boletim de Câmera (v2)

Contexto para o Claude Code continuar este projeto. Leia antes de mexer no código.

## Quem e para quê

- Dono: **Antonio** (Setup Filmes, Goiânia) — trabalha como 1º AC / DoP. Fala português; responda em português.
- App de **boletim de câmera** (camera report) para usar **no set**, inspirado no Pocket AC.
- Prioridades, nesta ordem: **funcionar 100% offline**, **velocidade no set (quase sem digitar)**, legibilidade sob sol,
  dados seguros (nunca perder um take).
- Usuários: assistentes de câmera com conta própria (e-mail + senha). Projetos podem ser compartilhados.

## Estado atual (set/2026)

- v2 construída do zero e testada (testes E2E com backend Supabase simulado — ver `tests/`).
- Supabase: projeto criado, `supabase/schema.sql` já executado, "Confirm email" desligado.
- `public/config.js` preenchido (projeto `gfqfmepxcqrvsnhfdviv`) e build gerado em 24/09/2026.
- **No ar:** https://setupfilmes.github.io/boletim/ (GitHub Pages, repo público `setupfilmes/boletim`).
- Supabase: `atualizacao-2026-09-24.sql` executado e Site URL configurada (24/09/2026). Keepalive testado (ok).
- **Pendente (testes adiados pelo Antonio):** instalar/usar offline no S25+ (Chrome), iPhone e iPad; "Tornar dono"
  com 2 contas; validar CSV DIT/ALE com um DIT ou no Resolve.
- **Ordem combinada (25/09/2026):** fotos por take (feito) → restaurar backup (JSON) → relatório por cartão →
  campo livre → importar cenas → testes Playwright em `tests/`. Depois: tempo real, merge por campo, excluir
  conta pelo app, domínio próprio.
- Ainda **não testado com Supabase real nem em aparelho real** (Samsung S25+, iPhone, iPad).
- A v1 (single-file, localStorage) foi abandonada; não há migração de dados dela.

## Comandos

```bash
npm install
npm run dev       # http://localhost:5173 — sem config.js preenchido, o app mostra a tela "Conectar ao banco"
npm run build     # gera dist/ (é isso que vai pro Netlify)
npm run preview   # serve dist/ localmente (testa service worker/offline)
```
Requer Node 20.19+ (recomendado Node 22 LTS).

## Stack

React 19 · Vite 8 · Tailwind CSS 4 (`@tailwindcss/vite`, sem tailwind.config) · vite-plugin-pwa (Workbox, generateSW)
· Dexie 4 + dexie-react-hooks (IndexedDB) · @supabase/supabase-js 2 · react-router 8 (**HashRouter**)
· jsPDF + jspdf-autotable · fontes Syne + DM Mono via @fontsource (empacotadas, funcionam offline).
JavaScript (sem TypeScript). Sem backend próprio: Supabase (Postgres + Auth + RLS) + site estático.

## Arquitetura — "local primeiro"

```
UI (screens) ──> repo.js ──> IndexedDB (Dexie, 1 banco por usuário: boletim_<userId>)
                                 │  linhas com _dirty=1, _rev, _err
                              sync.js  <──>  Supabase (PostgREST + RLS)
```

- **Toda gravação** passa por `src/lib/repo.js`: grava no IndexedDB na hora, marca `_dirty=1`, incrementa `_rev`,
  chama `scheduleSync()`. A UI lê com `useLiveQuery` (`src/lib/hooks.js`) — nunca direto do Supabase
  (exceção: aba Equipe, que é online por natureza).
- **`src/lib/sync.js`**:
  - *push*: tabelas na ordem `projects, kit_items, scenes, shots, takes` (pais antes dos filhos); `upsert` em lotes
    de 200; se o lote falhar, tenta linha a linha e grava `_err` na linha recusada. Só limpa `_dirty` se `_rev`
    não mudou durante o envio. Linha com `deleted=true` enviada com sucesso é apagada do aparelho.
  - *pull*: lista completa de `projects` (detecta projeto novo/compartilhado/removido) + `project_members` do
    usuário (papéis → meta `roles`) + incremental por tabela usando cursor `updated_at` (relógio do **servidor**,
    trigger `touch_updated_at`) com 60 s de sobreposição. Projeto que aparece pela 1ª vez → baixa todos os
    filhos dele. **Mescla por campo (11/11/2026):** cada linha guarda `_base` (valores do servidor na última
    conversa); a sync agora **recebe antes de enviar**, mescla campo a campo a linha pendente com a do servidor
    (`mergeRow`; jsonb de objeto como `extra`/`kit` mescla por chave) e envia só os campos alterados com `update`
    por linha (`pushChanged`; linha sem `_base` = nova ou de antes desta versão → `upsert` inteiro, como antes).
  - Dispara: login, evento `online`, app voltando ao primeiro plano, a cada 60 s, e 1,5 s após gravações.
- **Exclusão = soft delete** (`deleted=true`) para propagar entre aparelhos. Excluir cena/plano marca os
  filhos também. Excluir projeto (só o dono) marca o projeto e remove os filhos localmente.
- **IDs são UUID gerados no aparelho** (funciona offline). Itens de kit usam UUID determinístico
  (`stableUuid(userId|categoria|valor)`) para não duplicar entre aparelhos.
- **Auth offline** (`src/auth.jsx`): guarda `boletim.lastUser` no localStorage. Se não houver sessão válida
  (offline/expirada), entra em modo "só no aparelho" (`sessionOk=false`) em vez de mandar pro login.
  `getSession()` tem um timeout de 2,5 s (200 ms se offline) porque o supabase-js pode ficar ~30 s tentando renovar
  o token sem internet. `SIGNED_OUT` não iniciado pelo usuário **não** tira o usuário do app.
- **Config** (`public/config.js` → `window.APP_CONFIG`): carregado fora do bundle para poder editar sem rebuild.
  Fica fora do precache do SW (NetworkFirst) e o app guarda uma cópia em `localStorage` (`boletim.config.cache`)
  porque no 1º acesso o SW ainda não controla a página → sem essa cópia, o app abriria offline sem config.
  Fallback: tela `Setup.jsx` salva URL/chave só no aparelho (`boletim.config`).

## Modelo de dados (`supabase/schema.sql`)

`projects` (owner_id, título, equipe, `kit` jsonb `{lens:[], filter:[]}`) → `scenes` (number texto, int_ext, period,
location) → `shots` (code, shot_type) → `takes` (take_number, shoot_date = diária, camera, roll, clip, lens, t_stop,
filters jsonb[], focus, iso, shutter, fps, wb, status good|ng|check, notes, recorded_at).
`project_id` é denormalizado em scenes/shots/takes (RLS e sync simples). `kit_items` por usuário (category ∈
lens, filter, tstop, focus, iso, shutter, fps, wb, camera). `project_members` (editor|viewer).
Todos os campos de câmera são **texto** (ex.: "T2.8", "180°", "1/50").

Segurança só no banco (RLS): `can_access_project()`, `can_edit_project()`, `is_project_owner()` (security definer);
trigger `guard_project_update` impede não-dono de trocar dono ou excluir; RPC `add_project_member(project, email,
role)` busca a conta em `auth.users`. O schema é **idempotente** (pode rodar de novo). Para mudar o schema:
editar `schema.sql` mantendo idempotência (`if not exists`, `create or replace`, `drop policy if exists`)
e **também** atualizar `COLUMNS` em `src/lib/db.js` (lista do que é enviado no push) e, se criar índice local,
a versão do Dexie em `openDb()` (`db.version(2).stores(...)` — nunca editar a versão 1).

## Multicâmera (`src/lib/cameras.js`)

- Câmeras do projeto em `project.kit.cameras = [{ id: 'A', body: 'Alexa Mini LF' }, …]` (dentro do jsonb `kit`,
  **sem mudança de schema**). Com 2+ câmeras o projeto é multicâmera; com 0–1, tudo funciona como antes.
  No `ProjectForm`: contador − [n] + (padrão 1, digitável, máx. 26 = A–Z) e um campo de modelo/nome por câmera;
  `camera_body` é preenchido a partir delas (projetos antigos: `camera_body` vira o corpo da câmera A).
- Modelo: **uma linha de `takes` por câmera** — o take da claquete é o grupo `shot_id + take_number`
  (`takeKey`, `groupTakes`). Motivo: a sync é "último envio vence" por linha; linhas separadas = dois aparelhos
  nunca sobrescrevem a câmera um do outro. Status, notas, cartão e clipe são por câmera.
- Uso padrão do Antonio: **um AC anota todas as câmeras**. `+ TAKE` cria o take para as câmeras que rodaram no
  take anterior do plano (sem histórico: todas as do projeto). "+ B" nas abas inclui uma câmera no take;
  opções do take → "Câmera B não rodou" remove. Nº do take e diária editados valem para o grupo todo.
- Grudados por câmera (`takeRow` em `repo.js`); câmera sem histórico herda só ISO/shutter/FPS/WB de qualquer câmera.
- Contagens nas listas (`countTakes`) contam takes da claquete, não linhas.
- PDF **combinado** (decisão do Antonio): coluna "Multicam" (A+B), sombreado por take, linha com os planos que
  rodaram em multicâmera e corpo de cada câmera no cabeçalho. CSV também tem a coluna "Multicam".
- **Planos vinculados** (A no 12A, B no 12B, mesma claquete): `shots.link_id` (planos com o mesmo uuid rodam
  juntos, mesma cena) + `shots.cameras` (jsonb, câmeras do plano). Editados no `ShotForm` ("Câmeras deste plano" e
  "Roda junto com"). A tela do plano carrega os takes de todos os vinculados (`useTakesByShots`); abas mostram
  câmera + plano; `+ TAKE` cria o mesmo número em todos, cada plano com suas câmeras. `takeKey(t, shotsById)`
  trata planos vinculados como uma claquete (contagens e relatório). No PDF/CSV os planos vinculados ficam juntos
  (ordenados pelo 1º plano do grupo) e a coluna Multicam mostra `A(12A)+B(12B)`.
  Desvincular = "não rodaram juntos": o histórico deixa de aparecer como multicâmera (para "a B parou de rodar",
  usar "Câmera B não rodou" no take).
- `link_id`/`cameras` só entram no envio quando a chave existe na linha (`pick` em `sync.js`), então planos
  antigos/sem vínculo sincronizam mesmo em banco sem essas colunas.

## Padrão da indústria no take (`src/lib/fields.js`)

- `takes.sound` ('sync'|'mos', grudado; padrão 'sync'), `takes.circled` (**aposentado em 11/11/2026**, ver
  "Continuidade"; coluna continua no banco),
  `takes.marks` (['pu','ser','tail','afs','ns']), `takes.extra` (objeto com os
  campos extras). Colunas criadas por `supabase/atualizacao-2026-09-24.sql` (também no `schema.sql`).
- Campos extras ligados por projeto em `project.kit.fields` (catálogo `EXTRA_FIELDS`: TC in/out, ND interno, LUT,
  codec, resolução, unidade, altura da lente, tilt, distância, VFX). `sticky` = vem do take anterior da mesma
  câmera; `perCamera` = no PDF vai para o cabeçalho por câmera (LUT/codec/resolução/unidade); o resto vai na
  coluna "Extras". Gravar sempre com `updateExtra()` (mescla com o objeto atual). Valores já usados no projeto
  viram opções da gaveta (`PickerSheet persist={false}` — não salva no kit, cuja categoria tem CHECK no banco).
- PDF: status GOOD com estrelas ("GOOD 5/5"); coluna "Claquete" (só se houver
  marcação, sigla + nome, 17 mm); coluna Som SYNC/MOS (MOS em amarelo); colunas curtas com
  `cellWidth: 'wrap'` (só `FLEX_COLS` quebram linha; Multicam 14 mm, Extras mín. 30 mm — sem isso os títulos
  quebram no meio e o PDF da demo dobra de páginas); `rowPageBreak: 'avoid'`.
- Para DIT/pós (aba Relatórios → "Arquivos para DIT / pós"): `buildDitCsv` (colunas em inglês, casa por
  `filenameBase` = clipe; no Silverstack usar "primeiros N caracteres" = 8 para A001C003) e `buildAle`
  (Avid Log Exchange, TAB; Name = clipe, Start/End = TC, Tracks V/VA1A2). **Não há formato público oficial do
  Silverstack — validar com um DIT real antes de prometer.**
- Letras de plano pulam I e O (`nextCode`).
- Nomenclatura (revisada em 24/09/2026 — termos de set; mesmo termo na tela e no PDF): Diária, Cena, Plano, Take,
  Cam, **Rolo** (não "Cartão"), **Clipe**, Lente, Foco, Filtros, T-Stop/ISO/Shutter/FPS/WB, GOOD/NG/CHECK, ★ Circulado,
  Som **SYNC / MOS**, marcações **sigla + nome** ("PU Pickup", "SER Série", "TAIL Claquete no fim", "AFS Recomeço",
  "NS Sem claquete" — `markFull`), equipe **"Dir. de foto"**, 1º/2º AC, DIT / Logger. Botão "Planilha" = CSV em
  português para Excel; CSV para DIT e ALE ficam no padrão internacional (só siglas, cabeçalhos em inglês).

## Fotos de referência por take (`src/lib/photos.js`, `components/TakePhotos.jsx`)

- Tabela `take_photos` (uma linha por foto) + Storage privado `take-photos/<projeto>/<take>/<foto>.jpg`
  (`supabase/atualizacao-2026-09-25-fotos.sql`; policies do Storage usam `can_access_project`/`can_edit_project`
  pelo 1º nível da pasta). Dexie **v2**: `take_photos` (sincronizada) + `photo_blobs` (só local: imagem + `pending`).
- Foto é reduzida no aparelho (máx. 1600 px, JPEG 0,82 ≈ 30–300 KB) → ~3.000+ fotos no 1 GB grátis.
- Sync: `uploadPhotos()` sobe as imagens pendentes **antes** do push; registros com imagem pendente não são
  enviados ainda. Foto excluída (soft delete) → após o push, `storage.remove` + apaga a cópia local. Foto que nunca
  subiu é apagada só localmente. Excluir take/plano/cena marca as fotos deles.
- Visualização baixa sob demanda (`getPhotoBlob`) e guarda em `photo_blobs` para ver offline depois.
- PDF: páginas finais "Fotos de referência" (12/página, legenda plano · take · câmera · hora · status); fotos que
  não estão no aparelho (offline) ficam de fora com aviso. Notas do take ganham "(n fotos)"; CSV tem coluna Fotos.
- Legenda / motivo por foto (`take_photos.caption`, até 500 caracteres): ao adicionar UMA foto o visualizador abre
  direto no campo; salva ao sair do campo/fechar. Miniatura com legenda mostra "Aa". PDF: até 3 linhas em itálico
  sob a foto; CSV: coluna "Legendas das fotos" (separadas por " | ").
- Aba antiga após deploy (lazy chunk do jsPDF sumiu): `vite:preloadError` em main.jsx e `staleBuild` em export.js
  recarregam a página uma vez (trava de 30 s em sessionStorage `boletim.staleReload`).

## Operação

- Convite por link/WhatsApp (`lib/inviteLink.js`, `components/InviteAcceptor.jsx`, SQL
  `atualizacao-2026-10-20-convite-link.sql`): dono gera `create_invite_link` (token 32 hex, 1 pessoa, 7 dias,
  cancelável) e envia por wa.me / compartilhar / copiar. Link `#/convite/<token>`: `captureInviteFromUrl()` (main.jsx,
  antes do login) guarda em localStorage `boletim.pendingInvite`; o Login mostra aviso (abre em "criar conta" se não
  há conta no aparelho); logado com sessão, `accept_invite_link` entra no projeto, sincroniza e abre. Se a pessoa
  confirmar o e-mail em outro navegador, o convite fica no aparelho onde abriu o link (pedir para abrir de novo).
- Compartilhamento (`Team.jsx`, SQL `atualizacao-2026-10-19-convites.sql`): `share_project` → 'added' (conta existe)
  ou 'invited' (guarda em `project_invites`; o gatilho `claim_invites_on_signup` em `auth.users` transforma em
  membro quando o e-mail é confirmado; o app também chama `claim_my_invites` 1x por sessão). Aviso: `project_members`
  tem `added_by_email`/`seen_at`; a sync grava os não vistos em `meta.newShares` → cartão "Abrir/OK" + selo "Novo"
  na lista (`Projects.jsx`) e toast global (`ShareWatcher`); dispensar → `meta.sharesSeenPending` →
  `mark_shares_seen` na próxima sync. Cliente tolera banco sem a atualização (fallback para `add_project_member`).
- **Diárias** (`src/lib/days.js`, `screens/Day.jsx`, SQL `atualizacao-2026-10-19-diarias.sql`): aba "Diárias" do
  projeto = pastas Dia 01, Dia 02… (+ "Roteiro" com todas as cenas). `shoot_days` (número + data; takes pertencem
  pela `shoot_date`) e `day_scenes` (cena na diária + `sort_order` = ordem de gravação arrumada com ▲▼). Cena gravada
  em 2 dias aparece nos 2. Diária/cena-na-diária que surgem de takes são "virtuais" em `deriveDays` com id
  determinístico (`stableUuid`) e `ensureDays` grava (ao abrir o projeto e em `createNextTake`) — 2 aparelhos geram
  a mesma linha. Cena com takes no dia não sai da pasta. Mudar a data da diária leva os takes junto. Cena/plano
  abertos de uma diária levam `?dia=`: plano mostra só os takes do dia (botão para ver os outros), numeração
  continua, take novo usa a data da diária (`whenForDay`). Sync ignora tabela ausente (PGRST205) sem travar.
  Cenas sem diária (criadas e não gravadas) aparecem no card "Cenas sem diária" da lista de Diárias — antes só no
  Roteiro e a equipe achou que tinham sumido (20/10/2026).
- Atualização do app: `main.jsx` recarrega a página quando o service worker novo assume (`controllerchange`), só se
  não houver campo focado/janela aberta (senão espera o app voltar à tela); procura versão nova ao voltar à tela e a
  cada 30 min. Antes, a aba seguia na versão antiga (com bug já corrigido) até ser fechada. Telas protegidas por
  `ErrorBoundary` (`SafeRoutes` em App.jsx): erro mostra mensagem + Voltar, nunca tela preta.
- `__APP_BUILD__` (vite.config.js) = data/hora da publicação, mostrada em Conta ("versão de 20/10 14:56"). Por
  isso o hash do `index-*.js` do GitHub difere do build local: para conferir o deploy, procure no JS publicado
  o texto novo (ex.: `curl …/assets/index-*.js | grep`), não compare nomes de arquivo.
- Relatórios (PDF/Planilha/DIT/ALE) em **ordem de gravação**: diária → cena na ordem da pasta da diária → hora do 1º registro do grupo do take
  (`startOf[takeKey]`); câmeras do mesmo take e planos vinculados juntos.
- `.github/workflows/keepalive.yml`: **todo dia** (08:17 BRT) chama `rpc/heartbeat` (grava/atualiza uma linha em
  `public.heartbeat` — escrita real; o `ping` só de leitura não impediu a pausa de 16/10/2026, 3 dias após um ping
  ok). Detecta projeto pausado (DNS do `<ref>.supabase.co` some → NXDOMAIN) e falha com mensagem clara (e-mail do
  GitHub); cai no `ping` se a função ainda não existir; religa a própria tarefa (`gh workflow enable`) por causa
  da regra de 60 dias sem commit. SQL: `atualizacao-2026-10-17-batimento.sql`.
  **Restauração automática (07/12/2026):** o projeto pausou em 22/11 e 30/11 mesmo com o batimento diário ok. Antes do
  batimento, a tarefa lê o estado pela API de gerenciamento (`GET api.supabase.com/v1/projects/<ref>`, segredo
  `SUPABASE_ACCESS_TOKEN` no GitHub, token pessoal do Supabase criado pelo Antonio); se `INACTIVE`, chama
  `POST …/restore`, espera `ACTIVE_HEALTHY` (até ~12 min) e o DNS voltar. Só falha se o token vencer/não tiver
  permissão, a restauração for recusada ou não voltar a tempo. Sem o segredo, segue como antes. Token vencido →
  criar outro em supabase.com/dashboard/account/tokens e trocar o segredo.
  O GitHub desativa workflows agendados em repositório sem commits por 60 dias — reativar em Actions se parar.
- Dono do projeto: `transfer_project(project, new_owner)` (RPC; aba Equipe → "Tornar dono"; o antigo vira
  editor). `projects.owner_id` agora é `on delete restrict`: apagar no painel uma conta dona de projetos falha.
- Android: instalar pelo **Chrome**. O Samsung Internet gera um pacote que o Play Protect bloqueia
  ("App de risco bloqueado"); `InstallHint` avisa e oferece "Abrir no Chrome" (intent).

## Mapa de arquivos

- `src/App.jsx` rotas (HashRouter): `/`, `/p/:projectId?tab=cenas|diarias|equipe|info`, `/p/:pid/s/:sceneId`,
  `/p/:pid/s/:sid/sh/:shotId`, `/kit`, `/conta`. Barra inferior só em `/`, `/kit`, `/conta`.
- `src/screens/Shot.jsx` — **tela principal do set** (takes, gavetas de presets, status, notas).
  Topo: `ShotNav` (‹ plano anterior · n/total · próximo › ou "+ Plano" no último; troca com `replace`).
  Card do take aberto: status → cartão/clipe/notas → campos de câmera. No celular os campos de câmera ficam
  recolhidos num resumo (abertos só no take 1 do plano); no tablet (`md+`) ficam sempre abertos.
- `src/lib/repo.js` — CRUD + `createNextTake()` (campos "grudados": `STICKY_FIELDS`, vêm do último take do plano;
  no 1º take do plano, do último take do **mesmo projeto**; projeto novo começa em branco — decisão de produto).
  Clipe: `incrCode()` do take gravado por último no **mesmo cartão** (qualquer plano); se esse take não tem clipe,
  o novo vem vazio (não "pula" números com base em takes antigos).
- `src/lib/demo.js` — `createDemoProject()`: projeto fictício "Noite Adentro" com 5 diárias (terminando hoje), 14 cenas
  todas filmadas, ~100 registros: 1 a 3 câmeras (C = crash cam no carro), planos vinculados, 2ª unidade, slow motion
  (B a 120 fps, A a 48), todas as marcações de claquete, VFX, todos os campos extras ligados (TC in/out em jam sync),
  nota em todo take (`AUTO_NOTES` quando o roteiro não traz), último take de hoje sem status, e 16 fotos de referência
  com legenda desenhadas em canvas (`drawRef`, 1280×720, ~20 KB). Botão em Conta → Demonstração e na lista vazia.
- `src/lib/export.js` — PDF (A4 paisagem) / CSV (`;` + BOM para Excel pt-BR) / backup JSON, tudo no aparelho.
  jsPDF usa Helvetica (Latin-1): `pdfSafe()` troca `∞` por `INF` etc. jsPDF é carregado com `import()` dentro de
  `buildPdf()` (bundle inicial menor); o chunk entra no precache do SW, então o PDF continua funcionando offline.
- `src/components/PickerSheet.jsx` — gaveta de botões grandes + "Adicionar novo" (salva no kit e no kit do projeto).
- `src/components/ui.jsx` — Btn, Sheet (gaveta), TopBar, Field, TextInput, ChipSelect, DialogProvider
  (`confirm`, `actionSheet`, `notify`). **Não usar `window.confirm/alert`.**
- `src/lib/kit.js` — categorias e kit padrão (lentes, ND/Pro-Mist, T-stops, foco, ISO, shutter, FPS, WB, câmeras).
- `src/index.css` — tokens de tema (escuro padrão + `data-theme="sun"` alto contraste). Cores via
  `bg-bg, bg-surface, bg-surface2, border-line, text-ink, text-muted, accent, good, ng, check`.

## Convenções e armadilhas já resolvidas (não reintroduzir)

- Mobile-first, alvos de toque ≥ 48 px, inputs com 16 px (evita zoom no iOS). Testar em 360 px, 412 px e iPad
  (820×1180 e 1180×820) — **sem rolagem horizontal**.
- `.grid > * { min-width: 0 }` global: sem isso, texto com `truncate` alarga a página no celular.
- `safe-top`/`safe-bottom`/`pb-bar` são `@utility` (em camada). Se virarem CSS solto, sobrescrevem `pb-4` etc.
- `Field` é `<div role="group">`, não `<label>` — label envolvendo chips fazia o toque no título acionar o 1º botão.
- `IconBtn` tem `shrink-0`; linhas de lista usam `min-w-0` no bloco de texto.
- Supabase usa fluxo *implicit* (tokens no `#` da URL). Funciona com o HashRouter porque o Router só monta depois
  de `getSession()`; recuperação de senha abre a tela `NewPassword`. Não trocar para PKCE sem pensar: no iOS o link
  do e-mail abre no Safari, que não compartilha armazenamento com o app instalado.
- Layout tablet: listas `md:grid-cols-2 lg:grid-cols-3`, campos do take `md:grid-cols-4`, gavetas centralizadas
  `md:max-w-2xl`. Manifest `orientation: 'any'`.
- Textos da interface em português do Brasil. Datas dd/mm/aaaa.

## Deploy (automático)

Push na `main` → GitHub Action `.github/workflows/deploy.yml` (npm ci + build) → GitHub Pages.
Endereço: https://setupfilmes.github.io/boletim/ . Acompanhar em github.com/setupfilmes/boletim/actions.
O git local já está autenticado como `setupfilmes` (Git Credential Manager); não há `gh` instalado — para a API do
GitHub, usar o token de `git credential fill` (sem exibi-lo). No Windows, mandar JSON para o curl via arquivo
(`--data-binary @arquivo`): JSON inline no Git Bash chega corrompido.

1. `public/config.js`: `SUPABASE_URL` = `https://<ref>.supabase.co`; `SUPABASE_ANON_KEY` = publishable key
   (`sb_publishable_...`). **Nunca** a secret key. O repo é **público**: nada de segredo no código.
2. Supabase → Authentication → URL Configuration → Site URL = `https://setupfilmes.github.io/boletim/`
   e Redirect URLs com `https://setupfilmes.github.io/boletim/**`.
3. Os aparelhos instalados pegam a versão nova sozinhos (às vezes só na 2ª abertura do app).
4. Mudou só o `config.js`? Faça push mesmo assim para os aparelhos já instalados pegarem.
5. Supabase grátis pausa após 7 dias sem acesso (dados preservados; "Restore" no painel).

## Testes (`tests/`)

Scripts Playwright usados no desenvolvimento, contra um "Supabase de mentira" local:
Postgres 16 + PostgREST 12 + `tests/gateway.mjs` (auth mínima compatível com GoTrue + proxy `/rest/v1`).
`bootstrap.sql` cria os papéis/`auth.users`/`auth.uid()` que o schema espera; `rls_test.sql` testa as permissões.
Os caminhos nos scripts são do ambiente original (Linux) — adapte antes de rodar. Cobertura: cadastro, projeto
exemplo, takes via presets, campos grudados, offline + recarregar, PDF/CSV offline, sincronização ao voltar,
compartilhamento entre 2 contas, soft delete, logout/login, sessão expirada offline, link de nova senha, layout iPad.
Alternativa mais simples no Windows: Supabase CLI (`npx supabase start`, requer Docker).
**Desatualizado:** `e2e.mjs` usa o projeto de exemplo "A Tela" (32 cenas), que foi removido do app (só existe
a demonstração "Noite Adentro", `src/lib/demo.js`). Reescrever esses passos antes de rodar de novo.

## Ideias para próximas versões (não implementadas)

- Tempo real (Supabase Realtime) para 2 câmeras editando ao mesmo tempo.
- Importar lista de cenas (CSV do roteiro/ordem do dia).
- Relatório por cartão/rolo para o DIT.
- Resolver conflitos com merge por campo (hoje: último envio vence por linha).
- Validar CSV DIT/ALE com Silverstack/Resolve reais e ajustar colunas.

## Ambientes (desde 20/10/2026)

- **Produção** = ramo `main` → GitHub Actions → GitHub Pages (https://setupfilmes.github.io/boletim/). É o app da
  equipe no dia a dia: só entra o que já foi testado e aprovado pelo Antonio.
- **Teste** = ramo `dev` → Cloudflare Pages (projeto criado em 11/11/2026; o nome `boletim-dev` não pegou e o endereço ficou https://boletim-42s.pages.dev), build com
  `APP_ENV=test`: faixa "AMBIENTE DE TESTE" (`EnvBanner`), ícone/manifest "Boletim TESTE". Domínio próprio de
  propósito: no mesmo `github.io` o navegador misturaria os dados guardados (IndexedDB/localStorage) dos dois.
- Os dois usam o MESMO Supabase (produção) — testar com contas de teste. Mudança de banco: criar Supabase de teste
  antes (plano grátis: 2 projetos por organização).
- Fluxo: trabalho novo (ex.: redesign do Claude Design) no `dev` → Antonio testa no endereço de teste → merge
  `dev` → `main`. Correção urgente: direto no `main` e depois `git merge main` no `dev`.
- Cloudflare Pages: produção do projeto = ramo `dev`; build `npm run build`; saída `dist`; variáveis `APP_ENV=test`,
  `NODE_VERSION=22`. Supabase Auth → Redirect URLs precisa ter `https://boletim-42s.pages.dev/**` (confirmação de
  e-mail e nova senha voltam para o ambiente onde foram pedidas: `emailRedirectTo`/`redirectTo` = origem atual).

## Redesign do Claude Design (ramo dev, 10/11/2026)

Origem: design system "Boletim de Câmera" (https://claude.ai/artifact/HA9tfeWAV2tVzT1bTrH96Y — README, navegação,
fluxos, tokens) e protótipo (https://claude.ai/artifact/B4A9V29rLeUegNxszQ6wno). Backup antes: tags `antes-redesign`
(dev) e `producao-antes-redesign` (main). Feito em 5 commits no `dev`:
1. **Visual** — `src/ds/`: `tokens.css` (4 temas em `<html data-theme="claro|escuro|sol|noite">`; padrão escuro; antigos
   dark/sun migram), fontes Atkinson Hyperlegible (Next + Mono) empacotadas, `bundle.css` (classes `bc-*`, em
   `@layer components` — sem a camada o `button{color:inherit}` dele apagava as cores do Tailwind), `components.jsx`
   (componentes do DS em React: Button, StatusPicker, TakeNumber, FieldTile, CenaCard, PlanoCard, TakeRow, TabBar…),
   `overrides.css` (ajustes nossos; não editar bundle.css para poder atualizar do Claude Design — ex.: `.bc-sr`
   absoluto vazava das fileiras roláveis e alargava a página). Nomes antigos do Tailwind (bg, surface, ink, accent,
   muted…) apontam para os tokens; `text-check` virou `text-check-ink` (âmbar só como preenchimento).
2. **Navegação** — Projetos (`ProjetoCard`, hoje primeiro) → projeto com `TabBar` Hoje · Diárias · Roteiro · Relatórios
   (`?tab=`); menu ⋮: ficha (`/p/:id/ficha`), equipe (`/p/:id/equipe`), tema. Hoje = `DayBody` da diária de hoje
   (cria com 1 toque). Cena = `PlanoCard` por plano (últimos takes em chips, "Gravar N", "Todos os N takes").
3. **Registro** (`Shot.jsx`) — modos: registro (padrão), `?take=N` (conferir/corrigir), `?lista=1`. O take do registro
   é **rascunho** (`previewNextTake`) até o 1º toque: status/circular/campo/nota/foto/Próximo chamam `materialize()`
   (`createNextTake`, uma vez só) — sair sem tocar não cria take vazio. Rodapé fixo (GOOD/NG/CHECK + "Próximo · Take
   N+1"), grade `FieldTile` com MUDOU (vs. take anterior da mesma câmera), abas `CameraTabs`, "Usar em todas", selo
   "Take N salvo no aparelho" com "Corrigir". Som e claquete valem para todas as câmeras do take.
4. **Ficha técnica** (`ProjectPages.jsx`, `lib/ficha.js`) — salva a cada campo; novos dados em `project.kit.ficha`
   (codigo, ano, video_assist, codec, resolucao, fps, aspect, cor, lut), `kit.cameras[].serial`, `kit.numeracao`
   (cena | numeros | letras → só muda a sugestão de nome do plano). Sem mudança de banco. Mudança feita em `?take=N` ou
   na tabela do computador grava `takes.extra.corrigido_em` → "Corrigido às" na tela, `*` na hora do PDF (com legenda),
   coluna "Corrigido em" na planilha. Tipo de foto (Continuidade/VFX/Posição de câmera) = prefixo da legenda.
   PDF: cabeçalho com ano/código, linha "Câmeras" (com nº de série) e "Formato"; CSV DIT ganha `cameraSerial` e usa
   LUT/codec/resolução da ficha quando o take não tem.
5. **Computador** (`Desk.jsx`, ≥ 1024 px via `matchMedia`) — 3 colunas: lateral (projeto, sincronização, navegação,
   diárias, tema) · cenas da diária/roteiro · cena com abas de planos e tabela de takes editável (clique/Enter edita,
   Enter salva e desce, Tab direita, Esc cancela; status G/N/C; claquete por siglas; filtros separados por +).
   Ainda não feito: seleção múltipla na tabela, mover takes entre planos.
   **Arrastar cenas (11/11/2026):** a alça ⠿ do `CenaCard` (prop `alca`) arrasta para mudar a ordem de gravação da
   diária — `lib/useDragReorder.js` (Pointer Events: dedo, mouse e caneta; ↑/↓ com a alça focada; os outros cartões abrem
   espaço; rola sozinho perto da borda; mostra a ordem nova na hora) + `reorderDay(day, ids)` em `days.js`. Vale na
   diária/Hoje (`DayBody`) e na coluna de cenas do computador (`Desk`, só fora do Roteiro). Subir/Descer/Tirar continuam
   em "Reordenar".

## Continuidade e importação do Resolve (ramo `continuidade`, 11/11/2026)

Decisões do Antonio (11/11/2026), a partir dos relatórios da continuísta do Desce do Salto:
- **Um status só**, padrão internacional GOOD / NG / CHECK, e **estrelas** (`takes.rating` 1–5) **independentes do status**
  (pedido do Antonio): trocar o status não mexe nas estrelas; tocar na estrela marcada apaga. Em GOOD: 5 = VALEU,
  1–4 = RESERVA; GOOD sem estrelas conta como 5
  (`ratingOf`, `resultOf` em `fields.js`). O **circulado saiu** do app e do PDF (as estrelas tomam o lugar).
- No Resolve: GOOD = **Good Take** (coluna `Tag` = 1), NG = **Rejected** (`Tag` = 2), estrelas = `Rating`, cor do clipe:
  Green valeu · Yellow reserva · Orange/Red não valeu · Purple checar · Brown/Blue falso REC / sem registro.
  Personagens: o campo "People" do Resolve 21 é preenchido pela análise de rostos (IntelliSearch), não dá para
  digitar → personagens irão num campo próprio + Keywords (testar coluna "People" na 1ª exportação).
- Colunas novas (`supabase/atualizacao-2026-11-11-continuidade.sql`, também no `schema.sql`): `takes.rating`,
  `clip_type` (falso_rec | ensaio | wild | insert | som), `duration`, `comments` (Comments do Resolve: notas de correção),
  `slate_as` (claquete marcada errada), `characters` (jsonb), `file_name` (nome real do arquivo); `shots.edit_note`.
  Só entram no envio quando existem na linha (`pick`). **Rodar o SQL antes de usar em produção.**
- `takeKey`: clipe com `clip_type` nunca se junta a um take.
- **Importar do Resolve** (`/importar`, botão na lista de projetos): `lib/resolveCsv.js` (puro, testável no Node) lê o
  "Export Metadata" (UTF-16 com BOM). O Resolve **não escapa aspas** dentro dos campos: o leitor testa as leituras
  possíveis e fica com a que dá o nº de colunas do cabeçalho com menos aspas fora do lugar (sem isso 4 clipes do Desce
  do Salto saíam desalinhados). Só arquivos de vídeo; reserva sem Rating entra com 3★; falso REC, ensaio e clipe sem
  cena/take vão para a cena "AVULSOS" (um plano por tipo); hora do take = data + TC de início (o relógio interno da
  câmera estava errado: arquivo A001_0919… gravado em 19/10). Prévia com diárias marcáveis (clipes sem "Shoot Day",
  ex.: teste de câmera de 17/09, começam desmarcados). `lib/resolveImport.js` grava tudo no aparelho e chama `ensureDays`.
  Desce do Salto (756 clipes .braw): 739 importados, 15 diárias, 88 cenas + AVULSOS, 29 cartões.
- Fases (todas feitas em 11/11/2026, testadas com o Desce do Salto importado em navegador automático, sem Supabase):
  1) base + mescla por campo; 2) importar do Resolve;
  3) **função de cada pessoa** (`lib/funcao.js`): o dono escolhe na aba Equipe (Tudo | Câmera | Continuidade), gravado em
     `project.kit.funcoes = { userId: 'camera' | 'continuidade' }` (sem mudança de banco; não é trava do banco, só da tela).
     `visao(project, uid)` → Câmera vê dados de câmera e marcações de claquete (rolo/clipe/som para todos); Continuidade vê
     status, estrelas, observação (`notes`, só dela), personagens, tempo, claquete errada, problema técnico e, dos dados
     de câmera, só a linha rolo · clipe. **Sem ninguém na Continuidade, a Câmera vê tudo.** Sem função = tudo. Vale na
     tela do take, na tabela do computador (colunas) e nos relatórios (os da continuidade só para quem a vê).
     Continuidade (`components/ContinuityBlock.jsx`) troca a grade de dados de câmera por: personagens (lista da ficha
     técnica `kit.personagens`, grudados do take anterior via `STICKY_FIELDS`), tempo (REC/CORTA → `duration`),
     claquete errada (`slate_as`), problema técnico (`extra.problemas`). Nota/foto/status/estrelas iguais para os dois.
     Tipos de clipe no set: botões "Foi falso REC" / "Foi ensaio" no registro (o clipe atual vira registro à parte e o
     take continua com o mesmo número) e "Tipo do clipe" nas opções do take. `groupTakes` põe clipe com `clip_type` num
     grupo próprio (`clipType`); `findTake` acha o take N ignorando esses; numeração (`planNextTake`, `nextNumber`)
     ignora clipes. Plano ganhou "Observação para a montagem" (`shots.edit_note`) no ShotForm.
  4) relatórios da continuidade (`lib/continuityReports.js`, aba Relatórios): progresso (por diária: início = 1º take,
     fim = último TC out, programadas = cenas da pasta da diária, omitidas com "remanejada p/ Dia X"), relatório final
     (por cena/plano: valeu, reservas com estrelas, dia/cartão, som, descrição, observação p/ montagem) e boletim diário
     (por cena; resultado colorido; por diária ou todas).
  5) CSV para o Resolve (`buildResolveCsv`, UTF-16 com BOM como o Resolve exporta; Media Pool → Import Metadata, casa pelo
     File Name): Tag 1/2, Rating, Clip Color/Flags, Keywords "CENA n" + personagens, People + Personagens (testar qual o
     Resolve aceita), Comments, EDL Clip Name `31-01-T02_A001C002`. Take sem `file_name` sai com o clipe e o app avisa.
  6) **Conferir cartão (DIT)** (`screens/CardCheck.jsx`, `/p/:id/cartao`, menu ⋮): escolher a pasta do cartão (só os nomes
     são lidos) ou o CSV do Resolve → conferem / clipes sem take / takes sem clipe / clipe repetido; casa pelo `file_name`
     e, se o take ainda não tem, pelo clipe (A001C003); botão grava o nome real do arquivo nos takes.
- **Cobertura de som** (pedido do Antonio, 11/11/2026): o som grava depois da cena (room tone, falas soltas, ambiente) e
  fica um "take solto". Botão "Cobertura de som" no registro do take → gaveta (`SoundSheet` em `Shot.jsx`): o que foi
  gravado (`extra.som`, lista `SOM_TIPOS`), falas de quem (`characters`), arquivo/take do gravador (`extra.som_arquivo`),
  observação (`notes`). Grava com `createSoundCoverage` (`repo.js`): `clip_type = 'som'`, sem câmera/rolo/clipe, número =
  próximo take (aparece depois do último take e não gasta número). Na lista: ícone de microfone + resumo (`somResumo`);
  tocar reabre a gaveta (editar/excluir). Registro só de som (`soundOnly`) fica **fora** do boletim de câmera, DIT, ALE
  e CSV do Resolve (`reportData(..., { incluirSom: false })`); entra na planilha (Resultado "COBERTURA DE SOM"), no
  boletim diário da continuidade e na observação do relatório final. `countTakes` não conta mais falso REC/ensaio/som.
- **Registros marcados que "sumiam" (12/11/2026, caso real na produção):** no plano 26.1 (tipo Insert) de um usuário, os 6
  takes estavam marcados com tipo do clipe (provavelmente "Insert", confundido com o tipo do plano). O cartão do plano
  dizia "Nenhum take ainda" + "Todos os 6 takes" + "Gravar 7", e na lista o toque não fazia nada (a `TakeEditSheet` só
  era montada no modo registro). Correções: lista abre as opções do registro; cartão do plano conta só takes de verdade
  e mostra "N insert · não contam como take" (prop `avulsos` do `PlanoCard`); próximo número ignora registros com tipo
  (Cena e Desk, igual à tela do plano); "Tipo do clipe" só oferece Falso REC / Ensaio / Cobertura de som (`SET_TYPES`;
  wild/insert continuam valendo para o que veio do Resolve); aviso na gaveta "para voltar a ser o take N, toque em Take";
  na lista, faixa "N registros marcados como Insert" com botão **Voltar a ser takes** (pula os que já têm take com o
  mesmo número).
- Falta: validar o CSV de volta no Resolve (Import Metadata) e o teste com o Supabase real (rodar o SQL antes).

## Câmera Blackmagic por Bluetooth (ramo `bluetooth`, 11/11/2026)

Conexão direta (Web Bluetooth), sem o app da Blackmagic. Protocolo traduzido do projeto **CCU Bridge**
(firmware ESP32; levantamento completo em `CCU_Bridge_LoRa/docs/bluetooth-blackmagic.md`, OneDrive do Antonio).
- `src/lib/bmd/protocol.js` — puro: UUIDs, `buildCommand` (preenche até múltiplo de 4), `parseMessages` (várias
  mensagens por indicação; ignora `FF 04 00 00 FF FF FF FF`), `applyMessage` (REC 10.1, codec 10.0, formato 1.9,
  ISO/WB/shutter, claquete categoria 12), `parseTimecode` (BCD, 4 últimos bytes invertidos, 2 bits altos da hora =
  marcador), `cmd.*` (projeto, cena, take, good take, rolo, REC). Testes: `node --test tests/bmd-protocol.test.mjs`
  (bytes reais da Pocket 4K).
- `src/lib/bmd/link.js` — conexão única fora do React (`useSyncExternalStore`), reconexão a cada 4 s, timecode por
  assinatura própria (`subscribeTimecode`, não re-renderiza a tela), REC/CORTA viram `recordings` com TC de início/fim,
  aviso `noData` se a câmera não mandar nada em 5 s (= não pareou). Única parte a trocar num app Capacitor.
- `src/screens/CameraLink.jsx` — tela de teste `#/camera` (abre **sem login**; não toca nos dados) e botão em Conta.
- **Testado em 11/11/2026, PC com Windows + Chrome + Pocket 4K:** timecode bate (pequeno atraso), REC/CORTA
  detectados, codec/FPS/ISO/claquete lidos certos, cena/take/good take escritos aparecem na câmera (marca o último
  take), REC e Parar pelo app funcionam.
- **Pareamento:** o Chrome não pede o PIN sozinho — a câmera aceita a conexão e a escrita do nome, mas fica muda.
  Na 1ª vez é preciso **parear pelo sistema** (Windows/Android → Bluetooth → adicionar → PIN da câmera); depois o
  site conecta direto. **Windows 11:** a câmera só aparece em "Adicionar dispositivo" com Bluetooth e dispositivos →
  Dispositivos → "Descoberta de dispositivos Bluetooth" = **Avançado**, e só quando nada está conectado nela (o site
  pendurado numa conexão a esconde). Se a câmera "esquecer" o aparelho (Bluetooth desligado pelo menu dela, ou
  pareada com outro), ela aceita e derruba a conexão em loop: remover o dispositivo no sistema e parear de novo
  (a tela avisa: `refused`). Sem pareamento, a conexão "funciona" mas a câmera não manda nada (tela: "Sem pareamento").
  Cada câmera fica pareada com **um aparelho por vez**.
- **REC pelo app** só em "Avançado" (fechado, no fim da tela), com confirmação em REC e em Parar — decisão do Antonio.
- **Gravações guardadas no aparelho** (`localStorage` `boletim.bt.recordings`). A câmera **não manda lista de clipes nem
  nome de arquivo** pelo Bluetooth. O que rodou sem conexão é deduzido ao reconectar (`detectGap` em protocol.js):
  retrato salvo (`boletim.bt.snapshot`: nº do take da claquete, tempo livre do cartão ativo, formato) × estado novo.
  Salto no take = nº de clipes (a câmera soma 1 por clipe — **conferir na Pocket**); queda no tempo livre = segundos
  gravados (só se cartão e formato iguais). REC que caiu no meio fecha sem TC de saída ("caiu"). Lista completa com
  nome dos arquivos: Conferir cartão / importar do Resolve.
- **Integração com o take — decisões do Antonio (11/11/2026):**
  - REC com a câmera conectada **cria o take no último plano aberto** (mesmo fora da tela do take; dá para mover depois).
  - ISO, WB, shutter, FPS, codec e resolução **lidos da câmera entram sozinhos** no take e valem mais que os "grudados".
    Lente, foco, filtros e T-stop continuam à mão (a Pocket não informa).
  - Multicâmera: **um celular conecta em todas as câmeras** (um AC anota tudo). Cada câmera Bluetooth fica ligada a
    uma letra do projeto (A, B…), e o app lembra a escolha.
  - Campo "Cena" da claquete da câmera = **cena + plano** ("12A"); o take vai no campo próprio.
  - Fluxo: abrir o take manda cena/take para a câmera → REC cria o take (TC in, hora, dados da câmera) → CORTA preenche
    TC out e duração → GOOD/NG marca o good take na câmera (vale para o último clipe) → Próximo manda o take seguinte.
    Clipes que rodaram sem conexão: o app avisa e cria os takes com um toque (sem TC).
  - **Fase 1 feita (11/11/2026, falta testar com a câmera):** `src/lib/bmd/session.js` (ligado por `CameraSession` em
    App.jsx, só com conta aberta) escuta as gravações do `link.js`: REC → usa o take que a tela já criou e ainda não teve
    REC (`setOpenTake`) ou `createNextTake` no último plano aberto (`setContext`, salvo em `boletim.bt.context`); grava
    `cameraFields()` (iso/shutter/fps/wb + extra.codec/resolution) e `extra.tc_in` + `extra.bt_rec` (id da gravação).
    CORTA → `extra.tc_out` e `duration` (pelo TC; só se vazio). Gravação vira take uma vez só (`boletim.bt.done`;
    as que já estavam na lista ao abrir o app são ignoradas). `syncSlate(label, n)` manda cena + nº do take que o
    próximo REC vai criar (n+1 se o take mostrado já teve REC); `statusChanged` manda good take só para o take do
    último REC. Clipes sem conexão ficam em `boletim.bt.gaps` → "Criar N takes" (`extra.bt_offline`, sem TC).
    Tela do take: `components/CameraBtBar.jsx` (conectar, TC/REC ao vivo, letra da câmera no multicâmera, clipes sem
    conexão), linha "TC in → out · duração" e "● REC" no cabeçalho do take; a tela pula para o take criado pelo REC.
    Multicâmera: a letra da câmera Bluetooth fica em `boletim.bt.letter` por projeto (uma câmera por vez, por enquanto).
  - Ordem: 1) uma câmera na tela do take; 2) multicâmera; 3) "Conferir cartão" casando também pelo TC de início;
    4) app de iPhone (Capacitor).
- **Sony (FX3, FX30) — teste, 11/11/2026, falta testar com a câmera:** `src/lib/bmd/sony.js` = protocolo do controle
  remoto Bluetooth (RMT-P1BT), **não oficial** (mapeado por terceiros: Greg Leeds, freemote, furble, Hypoxic). Serviço
  `8000FF00-FF00-FFFF-FFFF-FFFFFFFFFFFF`, comando FF01 (2 bytes: REC apertar 0x010F / soltar 0x010E), avisos FF02
  (3 bytes `02 D5 20` gravando / `02 D5 00` parada). Busca pelo código de fabricante Sony 0x012D. `link.connect('sony')`
  (marca em `boletim.bt.brand`); `session.js` não manda claquete nem good take para a Sony; sem aviso `noData`.
  Pela Sony vem só REC/CORTA: take com hora e duração pelo relógio, sem TC nem ISO/WB/shutter/FPS.
  **Funcionou com FX3 (11/11/2026, PC Windows + Chrome).** Pareamento: só conecta de verdade com a câmera pareada
  pelo sistema — FX3 em MENU → Rede → Bluetooth (função ligada, controle remoto Bluetooth ligado) → tela
  **Emparelhamento**, e no Windows "Adicionar dispositivo" (busca "Avançado") → ILME-FX3 → confirmar na câmera.
  Sem isso, o site "conecta" mas a câmera não manda avisos e não responde aos comandos (o envio desiste em 4 s).
  **Nome do arquivo não vem pelo Bluetooth** (o protocolo do controle remoto só tem botões e avisos).
  O controle completo da Sony (Creators' App / Monitor & Control) é por Wi-Fi (PTP/IP): o navegador não alcança; o kit
  oficial (Camera Remote SDK) só roda em computador. No app nativo (Capacitor) dá para estudar — projeto à parte.
- **iPhone/iPad:** nenhum navegador tem Web Bluetooth. Caminho: app com Capacitor + plugin BLE (trocar só `link.js`).
- Falta: testar no celular Android (S25+), conferir cena/take/good take no metadado do clipe no Resolve, e ligar à
  tela do plano (REC cria o take com TC in, CORTA preenche TC out/duração, app manda cena/take para a câmera).

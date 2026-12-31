# Treino-Ela · HANDOFF v1

PWA single-file de treino pra ela. **iPhone (desde 19/09/2026) — e o Android antigo enquanto durar; os dois sincronizam pelo mesmo Worker.** Fork do MeuTreino (do Lucas) que **já divergiu bastante** — não assuma que o que vale lá vale aqui.

**Última atualização:** 2026-12-30.02 (**Backup automático sem pedir exportação, nos dois apps.** SHELL v92)

- **Ninguém pede mais para exportar:** saiu o `checkBackupReminder`. Na aba Hoje, `nuvemAlertaHtml()` só aparece se a pessoa precisa agir (nuvem desligada, recusada, ou 3+ dias sem conseguir enviar); em dia, `nuvemLinhaHtml()` mostra "Guardado há X" no fim. "Agora não" cala por 30 dias, só naquele aparelho.
- **Ligar por código em celular com histórico:** Mais → Ligar a nuvem → "Colar o código" (`ligarPorCodigo`). Antes o código só era aceito com o app vazio. Testa antes de guardar e não troca ligação boa por ruim. Exportar fica como reserva em Mais.
- **Por que código e não link:** no iPhone o app da Tela de Início pode não dividir os dados com o Safari, e link com senha ficaria no histórico.
- **Teste:** `tools/tests/t_nuvem.js` (no repo do MeuTreino): avisos, código, volta inteira em aparelho limpo e separação dos dois apps.

**Antes:** 2026-12-29.02 (**Auditoria profunda: correções nos dois apps.** SHELL v91)

- **Paridade geral:** função de mesmo nome tem o mesmo corpo; diferença só com motivo em `tools/tests/paridade.json` (no repo do MeuTreino). Mexeu num app, rode `t_paridade.js`.
- **Dia do registro:** `diaReg()`/`setDiaReg()` (hoje ou ontem) valem para peso, comida, sono e cardio; voltar ao app em outro dia volta para hoje (`conferirTela`).
- **Peso do corpo:** uma implementação só (`bwDigita` → `bwFecha` → `bwGrava`); valor estranho pergunta ao SAIR do campo e, recusado, devolve o que estava salvo. Ritmo em `bwRitmo` (28 dias, com margem).
- **Dia curto:** a lista do que fica de fora é gravada em `ST.meta.shortDays[data]` e não muda no meio do treino; série feita em exercício cortado é bônus (`extraAberto`) e não encerra o treino.
- **Regulagem do aparelho:** `regulagemDe`, `regLinha`, `regBotao`; fica nas notas do exercício.
- **Média de sono e de passos:** no Hoje, com 3 dias ou mais.
- **Sync:** envio espaçado de 10 min (`nuvemAt`); cada registro funde por si (`_GAVETAS`, `fundirExmeta`).
- **Academia e casa no mesmo dia são dois treinos:** o registro leva `local`; `modoDoRegistro`, `somaDoTreino(…,modo)` e `_histKey` separam. Em casa, 0 kg é resposta válida.
- **Fotos:** nenhum exercício fica sem foto; as conferidas estão em `tools/tests/fotos-conferidas.json`.
- **Ordem de publicação:** Worker sem o alarme (W1), depois os DOIS apps, depois o Worker com o aviso pontual (W2). Esta ordem substitui a de 2026-12-29.01.

**Antes:** 2026-12-29.01 (**Troca com peso calculado + auditoria geral.** SHELL v91, cache com prefixo do app)

- **Peso do substituto:** `EXCAT` (ficha por exercício: movimento, família, equipamento, convenção do kg, razão) + `cargaEstimada()`. Mesmo movimento em outra vaga usa o peso real; mesma família converte com margem de 10 a 25%; sem dado comparável, o app NÃO chuta. `viesFamilia()` corrige pelo erro das estimativas passadas (carimbo `est` na sessão).
- **Origem das razões:** estudos onde há (Wong 2013, Saeterbakken 2011, Seo 2012), o resto tabela autorreportada (Strength Level). Não existe estudo supino → peck deck.
- **Exercício novo precisa de 3 coisas:** `EX_BANK`, `EXCAT` e, se houver foto CERTA, `PHOTO_LOCAL`. O `t_troca.js` cobra.
- **Fotos:** só arquivo local em `img/`.
- **✓ com campo vazio** grava o número em cinza (a meta); sem meta, pede os números.
- **Sync:** `unirSessao` junta série a série; sumiço em massa não vira lápide; senha do Worker fora do backup.
- **Ordem de publicação:** primeiro os DOIS apps, depois o Worker (`push-worker`, CORS sem PUT barrava o envio pelo navegador).
- **Regra dela mais fiel:** sobe só com TODAS as séries previstas no topo, mesma carga e nenhuma até a falha; no meio do treino a carga nunca sobe em exercício de sempre.
- **Continuam fora de propósito:** cobrança de peso/medida e dispensa da semana leve.

**Antes:** 2026-12-08.01 (do app dele: card de músculo parado, média de 4 semanas, "outra máquina" fora da progressão. NÃO portados de propósito: cobrança de peso/medida (evidência de auto-pesagem), dispensa da semana leve e troca de exercício (mudam o plano dela). SHELL v88)

- 08/12 (.03): semana leve tem botão "Treinar completo" (meta.semLeveAte).
- 08/12 (.02): botão Atualizar só testa a rede e recarrega (sem confirm, sem apagar SW/cache); não voltar ao modelo antigo.

**Antes:** 2026-12-07.01 (tempo estimado varia com treino, semana e séries extras. `paceFactor` = real ÷ modelo das séries de CADA sessão; nunca dividir pelo modelo do dia de hoje, que se cancela. SHELL v87)

**Antes:** 2026-11-24.03 (Meta por série seguindo as regras do PLANO dela; graviton ao contrário. SHELL v86)

### Meta por série (2026-11-24.02) — os dois apps, parâmetros diferentes
A Meta era um número único tirado da pior série, e a carga só subia com todas no topo. Agora cada série parte do que ela fez (`alvosPorSerie`), a carga sobe por `topoAtingido`, e o card mostra o esforço (`metaTxt`/`esforcoTxt`).
- **Aqui valem as regras do documento dela**: 1 a 3 reps sobrando em TODO exercício, sem falha; carga sobe só com o topo em TODAS as séries. A 24.02 afrouxou isso (subia com a pior a 1 rep do topo; isolador 0 a 2) e foi revertida na 24.03: o Lucas pediu para o app funcionar certo sem alterar o treino dela. Muda só o alvo por série. A dica "0-2 = ideal" e o princípio "0-3" passaram para 1-3.
- **Graviton:** o kg é AJUDA. A regra somava peso (30 → 32,5 = mais fácil) e lia tirar ajuda como queda. `ehAssistida`/`suggestAssistida`: bate o topo, tira um degrau; recorde, curva, travado, fadiga global e aquecimento ignoram. Confirmado em 24/11: ela anota a assistência.
- Testes: `MeuTreino/tools/tests/t_esforco_ela.js` (21).

**Antes:** 2026-11-15.01 (**Ajustes dela + auditoria** — treino 2 enxuto com graviton e bike 35, búlgaro e abdominal no 3, dia 5 só bike; sessão esquecida, semana leve como referência, atualização do PWA e mais 8 achados corrigidos. SHELL v82)

**Antes: 2026-11-09.01 (**Plano "Recomposição e glúteo"** — programa novo do documento dela, semana leve com 1 série a menos, descanso 105/55 s, e tempo do treino Normal · 45 min · Essencial. SHELL v81)

**Antes: 2026-09-29.01 (**Auditoria geral** — 5 achados corrigidos, incluindo um de tela branca; modelo de duração unificado. SHELL v80)

**Antes: 2026-09-28.01 (**Peso e reps não sobem mais juntos** — dois bugs meus na feature de ordem, com trava de invariante e varredura de todas as metas. SHELL v79)

**Antes: 2026-09-26.02 (**Semana parada é a semana leve** — pausa de 7+ dias recomeça o mesociclo em vez de avançar a fase no calendário. SHELL v78)

**Antes: 2026-09-26.01 (**Ordem do dia e troca de exercício** — reordenar/substituir só hoje ou sempre, reversível, com a meta recalculada pela posição; e **baixar a carga de propósito deixa de virar "travado"**. SHELL v77)

**Antes: 2026-09-19.01 (**Adaptação ao iPhone + sincronização entre aparelhos** — timer nativo via Atalhos de volta, push de aparelho novo, sync com carimbo/lápide, fotos na nuvem. SHELL v76)

**Antes: 2026-09-09.01 a .07 (auditoria com 5 agentes, 4 levas + textos de execução. SHELL v69-v75 — ver seção "Auditoria 2026-09-09")

**Antes: 2026-09-02.02 (push do descanso funcionando de verdade: worker dispara no segundo certo. SHELL v65)

**Antes: 2026-09-02.01 (auditoria de código/estrutura: Atalhos iOS removidos, push do descanso ligado, cardio semanal em minutos. SHELL v65)

**Antes: 2026-08-19.19 (**config do Worker ficou alcançável** — antes era impossível ligar o backup. SHELL v64)

**Antes: 2026-08-19.18 (medida com campo desconhecido não fica mais invisível. SHELL v63)

**Antes: 2026-08-19.17 (**Volta de pausa** + **tabela de alternativas reescrita** — era a do app dele. SHELL v62)

**Antes: 2026-08-19.14 (**Backup automático na nuvem** — restauração funde, não substitui. SHELL v59)

**Antes: 2026-08-19.13 (**Foco configurável** e faixas 12-16. SHELL v58)

**Antes: 2026-08-19.10 (**Auditoria completa**: 3 furos na fronteira de troca corrigidos, card do exercício reordenado, autorregulação por recuperação subjetiva. SHELL v55)

**Antes: 2026-08-19.06 (**Séries extras visíveis e removíveis** + **botão de abrir no navegador**. SHELL v51)

**Antes: 2026-08-19.05 (**Mesociclo com rampa de volume** — 4 semanas: base, base, acúmulo, semana leve. O deload agora corta as séries sozinho. SHELL v50)

**Antes: 2026-08-19.04 (**Porte do MeuTreino**: curva de progresso por exercício, fronteira de troca ("Troquei"/"Manter"), série extra e deload por fadiga medida. SHELL v49)

**Antes: 2026-08-19.03 (**Estado `carga-alta`** — o app nunca mandava BAIXAR carga; portado do MeuTreino. SHELL v48)

**Antes: 2026-08-15.04 (dia de mais cardio; camada de inteligência reescrita; auditoria de 8 bugs. SHELL v45)

## Ajustes dela + auditoria (2026-11-15.01)

### Programa (pedido dela)
- **Treino 2 · Superior + cardio**: barra assistida no graviton (no lugar da puxada), supino com halteres, remada baixa, desenvolvimento — 3×cada — e **bike 35 min**. Saíram tríceps, rosca, abdominal e prancha (core já está nos treinos 1, 3 e 4). Essencial = graviton + remada + desenvolvimento.
- **Treino 3**: **búlgaro 3×10-12/perna no lugar do coice** (`c3_bul`, histórico próprio, carga menor que no treino 1) e **abdominal na polia antes da bike** (`c3_abd`). Atenção: búlgaro voltou a ser 2×/semana (joelho — ver revisão de 21/07).
- **Dia 5 · só bike** (`E`, 40 min; em casa `e_1c`, caminhada se não tiver bike). Entra na rotação depois do treino 4. Sem seletor de tempo nem "mais cardio" (não há força pra cortar). `suggestedNextDay`, cards da home e PRs agora usam `diasProg()`.
- **Migração degrau 2** (`PROG_VER='2026-11-15'`, `migrarPlano1115`): arquiva só B, C e E do `ST.prog.academia`, a ordem desses dias e as trocas "sempre" de exercício que saiu; `progDesdeDia` por dia pro `paceFactor`; mesociclo NÃO recomeça. Aparelho que nunca migrou passa pelos dois degraus. `faixaDesde` + `sessoesDaFaixa`: ids cuja faixa de reps mudou em 09/11 recomeçam os contadores de travado/carga-alta (a carga de referência continua).

### Duração (modelo, sem histórico)
| | 1/A | 2/B | 3/C | 4/D | 5 |
|---|---|---|---|---|---|
| dela, semanas 1-3 | 67 | 74 | 69 | 62 | 40 |
| dele, semanas 1-2 | 68 | 73 | 68 | 75 | — |
| dele, semana 3 (acúmulo) | 80 | 75 | 77 | 80 | — |
| dele, semana 4 (metade) | 38 | 45 | 40 | 45 | — |
| dela, semana 4 (-1 série) | 55 | 64 | 56 | 50 | 40 |

O desencontro de 14/11 (treino D): ela muito provavelmente ainda estava na versão antiga (D antigo ≈ 89 min) e ele numa semana de ciclo diferente (a semana 4 dele corta pela metade). **Pendente:** igualar regra e calendário do ciclo nos dois apps (decisão do Lucas); bike 30 no treino 4 dela (decisão dela).

### Treino que passa da meia-noite (2026-11-24.01) — os DOIS apps
Bug grave relatado em 23→24/11: o treino da Priscila "sumiu" à meia-noite. As séries não foram apagadas — ficaram com a data de 23/11, e a tela passou a mostrar o "treino de hoje" (24/11, vazio); séries marcadas depois iam pra outra data, às vezes em outra sessão.
- **`diaTreino()`**: com sessão ativa (série nos últimos 90 min), tudo que é do treino usa a data do INÍCIO — registro das séries, tela, `lastSession`/`refSession`, ordem/troca de hoje, modo de tempo, "mais cardio", comentário, faxina de fantasmas. Peso, sono, macros seguem o calendário.
- **`sessaoVencida()`**: virar o dia não encerra mais; só 90 min sem série.
- **`juntarTreinoDaMeiaNoite()`** (boot e volta pro app, uma vez por treino): junta no dia do início (a) sessão com início e fim em dias diferentes e (b) duas sessões do mesmo treino em dias seguidos com até 60 min entre elas. Séries: se as de depois começam com as de antes, vale a lista de depois; senão concatena. Marca `juntado`.
- Testes: `t_meianoite.js` (30, com relógio falso `opts.agora` no harness). jsdom agora é local (`tools/tests/node_modules`, ignorado pelo git; `npm install` lá se faltar).

### Ciclo comum aos dois apps (2026-11-15.02, decisão do Lucas)
Os dois apps usam a mesma regra (a do plano dela): semanas 1-3 com as mesmas séries, semana 4 com 1 série a menos em cada exercício. Saíram, no app dele, o +1 da semana 3 e a metade da semana 4. `ancorarCicloComum()` põe `mesoDesde='2026-11-16'` (segunda) uma vez por aparelho e guarda a anterior em `mesoAntesComum`; âncora no futuro conta como semana 1. Pausa de 7+ dias e semana leve antecipada ainda re-ancoram cada app sozinho (desencontra os dois de novo — avisar se acontecer).

Duração (modelo): semanas 1-3 dele 68/73/68/75, dela 67/74/69/62 (+ dia 5: 40); semana 4 dele 51/52/51/54, dela 55/64/56/50.

### Auditoria de 15/11/2026 (3 auditores em paralelo: sessão, progressão, camadas) — os DOIS apps
Testes: `tools/tests/t_correcoes.js` (34 checagens, uma por achado confirmado).
- **Sessão esquecida cronometrava por dias.** Nada encerrava `ST.session.active`. Agora `encerrarSessaoVelha()` (boot, volta pro app, antes do auto-start) fecha sessão de outro dia ou com 90 min sem set, com fim no `lastSetAt` (carimbado a cada set). Sem set: descarta. `endSession` não grava registro de 0 sets (bloqueava o dia), data pelo `startAt`, sets dos dias que a sessão cobriu (meia-noite). Marcar set de OUTRO treino fecha a sessão anterior.
- **`paceFactor`**: só sessões de 10 min a 3 h com sets, mediana de verdade, 3 no mínimo. No app dela desconta a bike do tempo real (o modelo só conta peso — sem isso o fator saía ~1,4).
- **Sessão leve virava referência** (cortes 3→2, 5→3, -1 série): `upsertToday` carimba `plan` (séries planejadas) e `fase:'deload'`; `sessaoLeve(s,h,id)` usa o carimbo e, sem carimbo, as séries que o programa/bloco pede hoje (o MÁXIMO histórico fazia uma sessão com extras calar o "travado" pra sempre, e a troca de bloco 4→2 também).
- **Semana leve mandava "sobe carga"**: `suggestNext` repete carga e reps da referência na semana leve.
- **Antecipar a semana leve** re-ancora o ciclo (`mesoDesde = hoje-21`): depois dos 7 dias vem a semana 1, não outra semana leve.
- **Card mostra o motivo das séries**: `motivoSeries()` → "3 séries (semana leve · normal 5)", "(bloco perna · normal 4)", "(+1 da semana de acúmulo …)".
- **Fadiga**: `fadigaHoje` (previsão pra meta) ignora o que o modo curto cortou; `fadigaFeita` (carimbo) conta o que já tem série marcada e só carimba na 1ª marcação do dia.
- **Modo curto**: protege o 1º do PROGRAMA pelo id (não o adiantado); `foraHoje()` tira os cortados de `isWorkoutComplete`/`isLastPlannedPosition` (o treino não fechava). "Fazer agora · sempre" vai pro índice 0.
- **Atualização**: `sw.js` busca a PÁGINA na rede primeiro (4 s, depois cópia), e `checarVersaoNova()` mostra um aviso "Versão nova · Atualizar" ao abrir/voltar (a cada 20 min no máx.). Antes era cache-first e o PWA no iPhone ficava dias na versão velha.
- **Não corrigido (registrado):** treino que atravessa a meia-noite com troca "só hoje" no app dela (`toggleDone` por índice) — raro; sessões antigas sem carimbo `plan` em semana leve de -1 série continuam indistinguíveis de sessão normal.

## Plano "Recomposição e glúteo" (2026-11-09.01)

Fonte: `~/Downloads/Plano de treino recomposição e glúteo.docx` (09/11/2026). 4 dias (seg/ter/qui/sex), ~55 min de musculação + 20 de bike.

### Programa (`WK_GYM`)
| Dia | Treino | Exercícios |
|---|---|---|
| A | 1 · Glúteo + quadríceps | búlgaro 4×8-10/perna · sumô 3×10-12 · extensora 3×12-15 · abdutora 4×15-20 · abdominal polia 3×12-15 · bike 20 |
| B | 2 · Superior + core | puxada 3×8-12 · supino halteres 3×8-12 · remada baixa 3×10-12 · desenvolvimento 3×10-12 · tríceps corda 2×12-15 · rosca direta 2×12-15 · abdominal polia 3×12-15 · prancha 3×30-45 s · bike 20 |
| C | 3 · Posterior + glúteo (RDL pesado) | RDL 4×6-10 · flexora 4×10-12 · coice máquina 3×12-15/perna · hiperextensão 45° 3×12-15 · abdutora 3×15-20 · bike 20 |
| D | 4 · Glúteo volume (RDL leve) | leg press pés altos 3×10-12 · sumô 3×10-12 · RDL leve halteres 3×10-12 · flexora 2×12-15 · abdutora 3×15-20 · abdominal polia 3×12-15 · bike 20 |

- **Ids reaproveitados** onde o exercício é o mesmo (`c_3` búlgaro, `a_3` sumô, `a_2` extensora, `a_4`/`c_2`/`d_abd` abdutora, `b_8` abdominal, `b_1` RDL, `b_3`/`d_5s` flexora, `a_6` supino, `d_6` remada, `c_5` desenvolvimento, `d_2` RDL leve, bikes) — o histórico de carga continua valendo. Novos: `b2_*`, `c3_coi`, `c3_hip`, `d4_lp`, `d4_sum` (sumô do treino 4 tem carga menor, histórico separado), `d4_abd`.
- Panturrilha saiu (o plano não tem). A barra de volume some pra grupo que o programa não treina e ela não fez.
- Opções do plano viraram alternativas mapeadas: graviton (barra assistida / paralelas assistidas), afundo reverso e step-up no lugar do búlgaro se o joelho doer.
- **Descanso** do plano: `REST={comp:105, iso:55, core:55}` (era 150/90/75, herdado do app dele). Coice e hiperextensão são `iso` (sem aquecimento no modelo de duração).

### Mesociclo do plano
Semanas 1-3: mesmas séries, progride carga/reps. Semana 4: **1 série a menos em cada exercício** (piso 1), carga igual. Acabou a semana de acúmulo (+1) e o corte pela metade. A semana leve antecipada por fadiga segue a mesma regra.

### Migração (`migrarPlanoRecomposicao`, `ST.meta.progVer='2026-11-09'`)
Uma vez por aparelho, no boot. Arquiva em `ST.meta.progArquivo['2026-11-09']` o `ST.prog.academia`, a ordem/troca "sempre" da academia e os `swap` dos ids reaproveitados (notas ficam). Recomeça o mesociclo, grava `progDesde` (o `paceFactor` só usa sessões a partir daí). Casa e logs não são tocados. Aparelho sem dados só marca a versão.
- **Pegadinha 1:** `ST.prog` vazio faz a sync puxar o do outro aparelho (o antigo). Fica um marcador `ST.prog._plano20261109 = {}` — objeto vazio, não string (o `dayOfExId` itera `ST.prog[modo][dia]`).
- **Pegadinha 2:** `progM = progM+1`, não `Date.now()`: igual nos dois aparelhos que migrarem (senão trocavam o mesmo programa entre si — o teste de repouso pegou) e ainda vence o snapshot antigo.

### Tempo do treino: Normal · 45 min · Essencial
Porte do `shortPlan` dele (`shortDayMin`/`setShortDay`, `ST.meta.shortDays` por data). Diferença: **a bike encolhe primeiro, até 10 min**; depois saem exercícios protegendo o 1º do dia, um por músculo em foco e o piso de 3. Treino 2 tem `essencial:[...]` no programa = a lista "com pouco tempo" do plano. Um modo por dia: escolher tempo desliga o "mais cardio" e vice-versa. A tela diz o número real quando o piso impede o alvo (ex.: 45 min no treino 1 dá ~48).

### Duração (modelo do app, sem histórico)
| | 1/A | 2/B | 3/C | 4/D | média |
|---|---|---|---|---|---|
| dela, plano novo (peso + bike 20) | 67 | 75 | 56 | 62 | **65** |
| dele (só peso) | 68 | 73 | 68 | 75 | **71** |

**Pendente (decisão dela):** fechar a diferença nos treinos 3 e 4. Proposta mais leve: bike 20→30 no 3 e 20→30 no 4 (≈66 e 72), sem série a mais de perna em déficit.

### Verificação
`MeuTreino/tools/tests/t_plano.js` (45 checagens: programa, semana leve, migração com programa editado, idempotência, sync com aparelho antigo, modos de tempo, exclusão com mais cardio). Harness: seed não vazio do app dela já entra marcado com `progVer` (a migração reescreveria o estado do teste); `opts.migrar=true` desliga isso. `t_ordem` e `t_audit` ajustados ao programa/descanso novos. Suíte inteira passando.

## Antes de codar: ler primeiro
- **§ Diferenças pro MeuTreino** — o que diverge, e por quê. É onde mora quase todo bug de porte.
- **§ Auditoria 2026-08-15** — a rotação ABCD estava morta e o boot apagava cardio em silêncio. Entenda a causa antes de mexer em `ST.logs`.
- **`CREDITS.md`** — licenças das imagens (CC-BY exige atribuição).

## Perfil dela
- 33 anos, 166cm, ~60kg. Treina **3 a 4x/semana**, quase sempre na academia.
- **Objetivo principal: perda de gordura.** Depois: glúteo e membros inferiores.
- **Lesão no joelho.** A seleção de exercícios de hoje foi validada na prática (não incomoda) — trate como restrição dada. Sem corrida; bike só.
- Pescetariana (come peixe).

## Regras de produto (herdadas do MeuTreino, valem aqui)
- **Sem emojis em nada visível.** Usar SVG do objeto `I` ou texto puro.
- **Don't fix what isn't broken** nas funções centrais de progressão.
- **Storage isolado por feature**; migração **nunca destrutiva**.

---

## Quick facts
- **Produção:** https://lucasrobertoooo.github.io/meu-treino-ela/
- **Repo:** `lucasrobertoooo/meu-treino-ela` (público, exigência do Pages free)
- **Stack:** HTML/CSS/JS inline, 1 arquivo, sem build, sem dependência externa
- **Tamanho:** ~5.800 linhas / ~293KB

### Deploy
```bash
cd ~/Documents/Treino-Ela
# editar index.html
# OBRIGATÓRIO: bumpar treino-shell-vNN em sw.js, senão o cache não invalida
git add -A && git commit -m "..." && git push
```
No Android: abrir o app, puxar pra baixo (refresh), fechar e reabrir. `APP_VERSION` aparece no rodapé da aba Mais — use pra distinguir "não deployou" de "deployou bugado".

---

## Arquitetura: DOIS programas completos (não é o modelo do MeuTreino)

O MeuTreino tem `WK` (academia) + `HOME_SESSIONS` (5 sessões livres, storage separado em `freelog`).
Aqui é diferente:

- **`WK_GYM`** e **`WK_CASA`** são dois programas ABCD **completos e paralelos**.
- Alterna pelo toggle Academia/Casa → grava `ST.meta.local` (`'academia'` | `'casa'`).
- `_progMode()` → `'academia'|'casa'` · `_progBase()` → `WK_GYM|WK_CASA` · `dayEx(d)` → a lista de exercícios que está **de fato na tela**.
- Os ids dos dois conjuntos são disjuntos (casa termina em `c`: `a_1c`, `b_3c`...). **Nunca deixe colidir** — é isso que impede o log da academia de se misturar com o de casa.

### `ST.prog` — programa editável pelo usuário (não existe no MeuTreino)
Ela pode **trocar, adicionar e remover** exercício pelo app (`EX_BANK` + modal de edição).

- `ensureProgDay(d)` faz **snapshot do DIA INTEIRO** (`JSON.parse(JSON.stringify(...))`) em `ST.prog[modo][dia]`.
- **Armadilha:** a partir do primeiro toque em qualquer exercício daquele dia, o dia inteiro congela. Melhorias futuras que você fizer no `WK_GYM` **não chegam mais nesse dia**. Não há merge nem versionamento do snapshot.
- Exercício trocado/adicionado recebe id novo via `uid()` (`u3_18402`) — existe só em `ST.prog`, não no código.
- Consequência prática: **antes de "corrigir o programa no código", confira se o dia já está congelado** — senão o commit não muda nada no aparelho dela.

### `ST.logs` é keyado por **id estável**, não por posição
Diferença crítica pro MeuTreino, onde a chave é `A_0`, `B_3` (posicional).

- `exId(day,i)` devolve `dayEx(day)[i].id`.
- `migrateLogsStableId()` (flag `ST.meta._logsV2`) remapeou as chaves antigas uma vez.
- **Vantagem:** reordenar/mover exercício entre dias não embaralha histórico (no MeuTreino isso exigiu migração manual quando o core mudou de dia).
- **Custo:** o id **não é rótulo de dia**. `c_7` mora no dia A. Nunca deduza o dia por `id.split('_')[0]` — use **`dayOfExId(id)`**. Foi exatamente esse erro que matou a rotação ABCD (ver auditoria).

---

## Programa (academia — o que ela usa de fato)

| Dia | Nome | Foco |
|---|---|---|
| A | Inferior 1 | Quadríceps + Glúteo |
| B | Inferior 2 | Glúteo/Posterior + Cardio |
| C | **Superior** | Peito, Costas, Ombro, Braço + Cardio |
| D | Inferior 3 | Glúteo/Posterior + Cardio |

Volume semanal (séries diretas / equivalentes, se fizer os 4 dias): glúteo 11/18 · quadríceps 13/17 · posterior 13/13 · glúteo médio 8/8 · panturrilha 9 · core 9 · costas 6 · peito 3 · ombro ant 3 · ombro lat 2 · bíceps 2. **Total 79 séries + 70 min de cardio Z2.**

- **Cardio é um tipo de exercício** (`t:"cardio"`), sempre o último do dia, logado em **minutos** (input único, sem kg/RIR/timer). 15 min nos dias A/B/D, 25 min no C.
- `t` possíveis: `comp` · `iso` · `core` · `cardio`. `REST` só tem os 3 primeiros; cardio cai no fallback e não mostra botão de descanso.

### Restos do fork que NÃO são dela
- **`HOME_SESSIONS`** (5 templates: Core Completo, Panturrilha+Cardio, Posterior+Mobilidade, **Calistenia Peito+Tríceps**, **Ombro Lateral+Postura**) veio do MeuTreino e foi desenhado pras prioridades do Lucas (largura de ombro, peito superior). Usa `mg` que **nem existem** no `MG_LABELS` daqui (`peito_sup`, `ombro_post`) — esse volume é somado e depois sumido da tela. Ainda aparece na aba Hoje via `pickHomeSessions()`. **Ela já tem `WK_CASA`; isso aqui é redundante.**
- **Metas nutricionais default** (`proteinTarget||150`, `carbTarget||350`, `calTarget||2800`) são as do Lucas (homem, 75kg, ganho limpo). Pra ela, 2800 kcal é superávit. Só muda com decisão dele.

---

## Storage (localStorage, 16 chaves `treinoela_*` + 1 fora do backup)

```
logs, bw, sleep, protein, suppl, photos(legado), measures, cardio, meta,
session, freelog, exmeta, prog, measureCfg, photometa, photoCfg
```
- **Pixels de foto no IndexedDB** (`treinoela_photos_db`, store `pixels`); metadados leves em `photometa`.
- `prog` / `measureCfg` / `photoCfg` **não existem no MeuTreino**.
- **`treinoela_syncfp_v1`** (fora de `LS`, fora do backup): impressão digital de cada registro na última sincronização — só deste aparelho. Ver "Sincronização entre aparelhos".
- `ST.meta.tomb` = lápides de apagados (viaja no backup, fundida por data maior). `ST.meta.progM` = carimbo do programa editável.
- **`ST.meta.syncPat`** = token do GitHub do publisher `treino-status` (ver abaixo). **Excluído do backup de propósito** — o JSON do backup passa pelo share sheet.
- Backup: `exportData` cobre as 16 chaves; fotos têm export/import próprio (`exportPhotosBackup`). Import tem guarda `looksLikeAncientRawLogs` (formato pré-versionamento) — não remova, foi criada depois de uma corrupção real.

## Publisher `treino-status` (integração com o app "Meu Cuidado")
`publishTreinoStatus()` faz PUT de `treino-status.json` em `lucasrobertoooo/meu-cuidado-sync` usando um PAT colado na aba Mais. Só dispara se houver token. Não é sync de dados — publica só `{dia, foco, doneToday, local}`.

---

## Auditoria 2026-08-15 (8 correções, 50 asserts em node)

### CRÍTICO
1. **Rotação ABCD morta.** `suggestedNextDay()` e `todayTrainedDays()` faziam `id.split("_")[0]`, herdado da época em que a chave era posicional. Com id estável isso devolve `"a"`/`"b"` minúsculo → `indexOf` = −1 → `seq[0]` → o app sugeria **sempre o dia A**. E `todayTrainedDays()` retornava sempre vazio, então "✓ HOJE" nunca aparecia e a home vivia dizendo "Hoje · Inferior 1". Corrigido com **`dayOfExId(id)`** (consulta `ST.prog` primeiro, depois `WK_GYM`/`WK_CASA`, depois chave posicional antiga). Regressão entrou no commit `77e1d21`.
2. **Faxina do boot apagava dado em silêncio.** `cleanupPhantomSessions()` usa `hasValidDoneSafe`, que exigia `kg>0`. Toda sessão de cardio (só minutos) e todo exercício sem carga do programa de casa (flexão, prancha, agachamento na parede) era **deletado no boot seguinte**. Agora a regra é `done && reps>0`.
3. **Trocar exercício apagava o histórico pra sempre** (`delete ST.logs[old.id]`). O substituto já entra com id novo, então a progressão zera por construção — o delete só destruía dado. Removido.
4. **Datas em UTC.** `today()`/`todayISO()`/`dateAdd()` usavam `toISOString()`: das 21h à meia-noite tudo caía no dia seguinte. Novo helper **`localISO()`**.

### ALTO
5. **Cardio e corpo livre nunca contavam.** `isValidDone` exigia `kg>0`. A barra "Cardio" do volume semanal ficava sempre em 0, o dia não contava como treino (streak, "X/4 desta semana") e `isWorkoutComplete` nunca disparava, porque o cardio é o **último** exercício de todo dia. Regra nova: `done && reps>0`. Força (`suggestNext`, `bestE1RM`, `sessionTop`) continua exigindo `kg>0` por conta própria.
6. **Falso plateau.** `detectPlateau` comparava só e1RM e o Brzycki **capa reps em 12**. Em **16 dos 25** exercícios da academia (topo ≥13 reps) progredir 13→15→17 dá e1RM idêntico → o app acusava plateau e mandava trocar o exercício. Agora usa `sessionTop`/`cmpTop` (dupla progressão, o mesmo modelo que o `suggestNext` prescreve).
7. **Token do GitHub vazava no backup.** `syncPat` saía em texto puro no JSON que vai pro clipboard e pro share sheet. Removido do export (cópia rasa do `meta`, o token continua no app) e preservado no import.

### MÉDIO
8. **Incremento ignorava o equipamento** → `inferLoadStep(id)` deduz o passo (5/2.5/2/1) pelas cargas já usadas, com ≥2 cargas distintas. Sem configuração. Cardio não recebe mais sugestão de carga. **Preset do timer** 2:00 → **2:30**, alinhado com `REST.comp=150`.

### Efeito de transição (não é bug novo)
- Registros noturnos antigos continuam com data adiantada em 1 dia. Não reescrevi dado do usuário — migração cega seria pior que o sintoma. Some sozinho.
- **Histórico de cardio anterior a 15/08 provavelmente já foi apagado** pela faxina do boot. Não tem como recuperar sem um backup antigo.

### Verificação
50 asserts em node rodando o código real do app (`vm` + localStorage/DOM stubados): fuso, rotação nos 4 dias + modo casa + id trocado + chave antiga, plateau nos 5 cenários, cardio/corpo livre, faxina do boot, troca de exercício, incremento, backup, + smoke das 5 telas. **Sem navegador** (endereços locais bloqueados no ambiente) — o visual segue pra conferir no device.

---

## Camada de inteligência (2026-08-15.03)

O app dava conselho útil por ~8 semanas e depois repetia a mesma frase pra sempre. Simulei 24 semanas rodando o código real: da semana 10 à 24 ele mostrava "bateu o topo, sobe carga", "plateau" e "considere trocar" ao mesmo tempo, se contradizendo.

- **`progressState(id, ex)`** é o ponto único: um estado, uma mensagem, uma ação. Estados: `inicio`, `progredindo`, `tentando`, `travado-passo`, `fadiga`, `mantendo`, `trocar`, `travado`. Substituiu os três banners independentes. **Nada é gravado**: o conselho anterior é recalculado da sessão anterior via `suggestFrom`, então funciona sobre o histórico atual, sem migração e sem chave nova.
- **`globalLoadStep()` / `loadStepFor()`** — o app fabricava o platô que depois diagnosticava, sugerindo +1kg numa pilha de placas de 5. `inferLoadStep` sozinho não resolve: travada, o exercício nunca acumula 2 cargas distintas. Agora cai pro passo do app inteiro.
- **`sessionRIR()`** — o RIR era gravado em toda série e nenhuma função lia. 3+ sessões travadas com RIR ≤1 viram diagnóstico de fadiga, não "troque de exercício".
- **`bwTrend()`** — a progressão nunca lia `ST.bw`. Carga parada com peso caindo é massa magra preservada (Helms, Aragon & Fitschen 2014), não fracasso. **Depende de ela se pesar** (mínimo 4 pesagens em 28 dias); sem isso cai no estado genérico.
- **`autoDetectDeload()`** (no boot) — semana leve é o que ela FAZ, não o que declara. Janela móvel de 7 dias contra as 4 anteriores (alinhadas por dia da semana por construção); ≤60% do volume marca sozinho. Antes o alerta vermelho ficava aceso até alguém tocar em "Feito".
- **`refSession()`** — depois do deload o app prescrevia a carga do deload. Detecta sessão leve pelo número de séries e retoma de onde parou.
- **`shouldSwapExercise()`** perdeu o gatilho "12 semanas no mesmo exercício", que ficava aceso por meses. Só sugere depois de deload feito (Fonseca et al 2014 e Baz-Valle et al 2019 argumentam contra variar por variar).

## Dia de mais cardio (2026-08-15.04)

Toggle no topo do treino aberto (`cardioDayOn` / `toggleCardioDay` / `cardioPlan`). Ligado, apaga os exercícios que menos fazem falta hoje e estende a bike com o tempo liberado.

Ordem de decisão em `cardioPlan(d)`: (1) o que o corpo **ainda não recebeu esta semana** (`weeklyVolume` dos últimos 7 dias contra `MG_TARGETS`), (2) `MG_PRIORITY` (glúteo e glúteo médio), (3) composto sai por último, (4) o primeiro exercício do dia nunca sai. Teto: sempre sobram 3 exercícios de força.

Dias A/B/D dobram (15→30 min). O dia C não dobra (25→43): dobrar 25 min exigiria apagar quase o treino inteiro. **Quando não dobra, a UI diz o número real** (`plan.dobrou` é a flag honesta). Exercício apagado continua registrável e conta no volume. Marcação por data em `ST.meta.cardioDays`, expira em 30 dias, entra no backup.

## Metas dela + ritmo de perda visível (2026-08-19.01)

Resolve a primeira pendência aberta e um bug encontrado ao resolvê-la.

**Metas nutricionais eram as dele.** O app ensinava no princípio 9 "déficit lento ~0,5-0,7%/semana" e, na tela de metas, mandava o oposto: 2800 kcal com o rótulo *"Superávit leve pra hipertrofia. Ajuste pela balança: subir 0,2-0,4kg/sem"*, mais textos citando "75kg" e "se balança não sobe, +200 kcal". Agora: **1550 kcal / 130g proteína / 145g carbo**, estimados por Mifflin-St Jeor (60kg, 166cm, 33a → basal ~1310; gasto ~1900-2000 com 3-4 treinos + bike) menos ~400 de déficit. Rótulos reescritos pro perfil dela (pescetariana, perda de gordura) e o ajuste inverteu de "subir" para "descer 0,3-0,4kg/sem" (Garthe et al 2011). **São estimativa: quem manda é a balança.**

**`bwTrend()` subestimava o ritmo em 33%.** Ele comparava a média dos primeiros N pontos com a dos últimos N, mas dividia pelo período INTEIRO da janela — e o centro de cada grupo fica pra dentro das pontas. Com 4 pesagens semanais caindo 0,36kg/sem, reportava 0,24. Isso atrasava o estado `mantendo` da progressão (limiar -0,15) e teria contaminado o número novo da tela. Divisor agora é a distância entre os centroides dos dois grupos.

**Ritmo na aba Corpo (`bwRateInfo`).** O card de peso mostrava só "delta desde a primeira pesagem" — número que só cresce e nunca diz se o ritmo está certo. Agora mostra **kg/semana + %/semana + veredito** contra a faixa 0,5-0,8%: `no alvo` (verde), `rápido — segura, senão perde músculo` (vermelho), `devagar pro alvo` (âmbar), `estável`, `subindo`. Percentual é sobre o peso atual. Sem 4 pesagens em 28 dias não inventa número: convida a pesar.

Verificado com 18 asserts em node no código real (5 faixas de classificação, guardas de dados insuficientes, render dos 3 estados, metas na tela).

---

## Decisões por evidência — glúteo médio e extensora (2026-08-19.02)

Regra do Lucas: o treino se decide pela evidência, não por preferência. As duas pendências abertas foram fechadas assim.

**1. Abdução no dia D — FEITO.** Glúteo médio estava em 8 séries/semana (meta do app: 10), só em A e B; o dia D, que é de inferiores, não tinha nenhuma. **O próprio `WK_CASA` já tem "Abdução mini-band" no dia D** — ou seja, era inconsistência entre as duas versões do programa, não escolha de design. Entrou `d_abd` (cadeira abdutora 3×12-20) depois do búlgaro: **8→11 séries, 2→3 exposições**.
- Justificativa principal é **volume**, não frequência: a relação dose-resposta (Schoenfeld, Ogborn & Krieger 2017) sustenta subir séries num músculo prioritário abaixo da meta. O ganho de ir de 2 para 3 exposições é fraco na literatura quando o volume é igualado (Schoenfeld, Ogborn & Krieger 2016) — o que a 3ª exposição garante de fato é robustez: treinando 3-4x/semana, faltar A ou B deixava o glúteo médio com uma única dose na semana.
- Custo de fadiga é desprezível (isolador de quadril) e a carga no joelho é **zero** — abdução não move a articulação do joelho.
- Serve duplamente ao objetivo dela: glúteo médio é o que dá forma ao quadril visto de frente, e o fortalecimento de abdutores de quadril entra nas recomendações de manejo de dor patelofemoral junto com o trabalho de quadríceps (Willy et al 2019, JOSPT CPG).
- **id novo `d_abd`, não `d_3`**: ids reciclados grudariam num histórico antigo no celular dela.

**2. Cadeira extensora em A e B (dias consecutivos) — FICA.** Eu tinha aberto isso como pergunta pra ela; a evidência responde sem precisar perguntar.
- Fortalecimento de quadríceps é recomendação central no manejo de dor patelofemoral (Willy et al 2019, JOSPT CPG), que é a razão pela qual o exercício está no programa dela.
- Não há evidência de que isolador de articulação única em dias seguidos prejudique adaptação; o volume semanal e a recuperação é que mandam. 13 séries semanais dedicadas a quadríceps está dentro da faixa produtiva usual (Schoenfeld 2017).
- Ou seja: **a evidência recomenda manter.** Retirar seria trocar uma prática apoiada por literatura por uma preferência estética de calendário.

---

## Estado `carga-alta` — portado do MeuTreino (2026-08-19.03)

Mesmo beco sem saída que o app dele tinha: `suggestFrom` não possuía **nenhuma** saída que sugerisse reduzir carga. Ficando abaixo do piso da faixa, o app respondia "foca em chegar no mínimo" com a mesma carga, indefinidamente.

**Pesa mais aqui do que no app dele:** 28 das 71 faixas deste programa começam em 12+ reps, e em déficit calórico travar abaixo do piso é o esperado, não a exceção — progressão de carga estagna naturalmente quando se está comendo menos.

Dispara com 3+ sessões consecutivas abaixo do piso na mesma carga (ou maior); sugere descer um passo de equipamento (`loadStepFor`) ou 10%.

**Não usa o contador `travadas`:** com as reps oscilando 12→13→12→14 o topo sobe de vez em quando, `travadas` zera e o app classifica como `progredindo` enquanto ela está parada abaixo do piso há semanas. O sinal é ficar abaixo do piso, independente do vaivém de 1 rep.

Ordem em `progressState`: `tentando` → **`carga-alta`** → `travadas` → `progredindo` → `fadiga` → ... (o bloco precisa vir antes do early return de `progredindo`, senão nunca é alcançado no caso que trata).

Verificado com o cenário da cadeira abdutora travada em 40kg sem fechar 12 reps (antes: "40kg × 12" pra sempre; agora: 36kg × 12 com diagnóstico), 3 guardas de não-disparo, o caso de `t:'cardio'` (devolve null, sem alerta) e os 4 renders.

**Ainda NÃO portado do MeuTreino:** o modo "sessão curta" (Completo / 45 min / Essencial). Ela já tem o "dia de mais cardio", que resolve tempo por outro caminho — decidir se vale ter os dois.

---

## Porte do MeuTreino — etapa 1 (2026-08-19.04)

Quatro coisas que o app dele ganhou e este não tinha. **Não foi cópia cega**: o comentário do dia já existia aqui em formato próprio (`dayCommentBlock`/`saveDayComment`) e foi mantido, e o banco de exercícios com "+ Adicionar" é daqui e não existe lá.

**Vantagem estrutural deste app:** os logs são keyados por **id estável** (`exId` devolve `ex.id`, com `migrateLogsStableId`), não por posição — então acrescentar coisa aqui não corre o risco de grudar histórico no exercício errado, que é o que limita o app dele.

- **Curva de progresso** (`progressoScore`/`curvaProgresso`/`miniSpark`): sparkline das últimas 10 sessões + variação %, abaixo de 3 sessões não desenha. Usa Epley sem capa, não o e1RM Brzycki dos PRs — **28 das 71 faixas deste programa começam em 12+ reps**, onde o Brzycki capa e a curva sairia reta. PR e plateau seguem no Brzycki.
- **Fronteira de troca** (`markExerciseSwapped`/`snoozeSwap`): "Troquei" grava `ST.meta.swapAt[id]` e `progressSessions` passa a filtrar por ela — as cargas do exercício antigo param de contaminar o novo, sem deletar nada. "Manter esse" silencia por 8 semanas.
- **Série extra** (`addSet`): `nset` vira `max(planejado, salvo)`. Blindado pra nunca encolher o que já está gravado. Não aparece em exercício de cardio.
- **Deload por fadiga medida** (`fadigaGlobal`): o RIR era gravado em toda série e só alimentava o diagnóstico de um exercício. Agora o sinal é coletivo — ≥50% dos exercícios travados com RIR médio ≤1,5. **Vale mais aqui do que no app dele: em déficit a recuperação é pior.** Core e cardio ficam de fora; menos de 4 exercícios com histórico devolve `null`. O calendário virou rede de segurança em 7 semanas (era 5) e o alerta agora diz o número medido.

### Ainda não portado (etapa 2, precisa de decisão)
- **Blocos de ênfase + mesociclo com rampa de volume.** Os dele são "peito/braços ↔ perna"; aqui o objetivo principal é perda de gordura e glúteo já é foco permanente — o conteúdo dos blocos é decisão de programa. Sem o mesociclo, o deload aqui só **avisa**, não corta as séries sozinho.
- **Sessão curta** (Completo/45min/Essencial). Este app já tem o "dia de mais cardio", que resolve tempo por outro caminho. Ter os dois pode ficar redundante.

### Verificação
25 asserts no código real: métrica da curva nos dois eixos, fronteira zerando a progressão com `ST.logs` intacto, snooze silenciando, fadiga alta vs. saudável vs. dado insuficiente, série extra sem truncar, e os renders.

---

## Mesociclo — etapa 2 parcial (2026-08-19.05)

Da etapa 2 pendente, esta parte **não dependia de decisão de programa**: o mesociclo é universal; só os blocos de ênfase precisam do objetivo dela.

As séries eram fixas — progressão de **carga** existia, de **volume** não. Agora roda um ciclo de 4 semanas:

| Semana | Fase | Glúteo | Total |
|---|---|---|---|
| 1-2 | Base | 22 | 82 |
| 3 | Acúmulo | **28** | 88 |
| 4 | Semana leve | 12 | **50** (−39%) |

O **+1 do acúmulo entra só em glúteo e glúteo médio** (`MG_PRIORITY`, que já era dela). Quadríceps e superior ficam na base. **Cardio nunca muda** — é tempo, não série.

**Vale mais aqui do que no app dele:** em déficit calórico a recuperação é pior, então uma semana leve programada a cada 4 evita que a fadiga vire estagnação.

O corte do deload é ~39%, não 50% exatos, porque exercício de 3 séries arredonda pra 2 e não 1,5 — está na faixa usual (40-60%) e o piso de 1 série impede zerar exercício.

**O alerta de fadiga agora corta de verdade:** o botão era "Feito" (só marcava a data); virou **"Semana leve"**, que aciona `anteciparDeload()` e reduz as séries por 7 dias. E o alerta para de aparecer enquanto ela está em semana leve.

**Âncora:** `ST.meta.mesoDesde` é gravado no primeiro boot com a data de hoje, pra ela começar na semana 1 (base) em vez de cair no meio de um ciclo calculado retroativamente.

### Ainda pendente (precisa de decisão)
- **Blocos de ênfase.** Os dele são "peito/braços ↔ perna". Aqui o objetivo principal é perda de gordura e glúteo já é foco permanente — o conteúdo dos blocos é decisão de programa, não de código. Sem eles, o mesociclo roda sozinho e já entrega a rampa.
- **Sessão curta** (Completo/45min/Essencial) vs o **"dia de mais cardio"** que já existe aqui: escolher se convivem.

### Verificação
20 asserts: a rampa nas 8 semanas com ciclo 1-2-3-4, o acúmulo subindo só glúteo (quadríceps e cardio intactos), profundidade do deload comparada nos dois apps, antecipar cortando com `ST.logs` intacto, a âncora do primeiro boot, e os renders.

---

## Séries extras + abrir no navegador (2026-08-19.06)

Mesma dupla aplicada no MeuTreino, adaptada aqui.

- **Cabeçalho** mostra o **recomendado da fase** (`planned`, com a rampa do mesociclo) e um selo **`+N extra`** quando há sobra. Só no ramo NÃO-cardio: cardio é tempo, não série.
- **Linhas extras** com classe `.extra` e **botão ×** exclusivo delas. `isExtra` já nasce falso para `t:'cardio'`.
- **`removeSet(id,k)`** com a blindagem do `addSet` (nunca encolhe o que está gravado); confirma só quando a série tem registro.
- **"Abrir no navegador"** na aba Mais, com `?r=<timestamp>` no clique pra furar o cache do navegador. Aqui o alvo é Chrome/Android, mas o `<a target="_blank">` é o mesmo.

**Bug que os testes pegaram:** a substituição do cabeçalho caiu no `renderHomeDay`, onde `planned` não existe — quebraria as sessões de casa com `ReferenceError`. Revertido lá e aplicado no ramo certo do `renderDay`. A bateria passou a renderizar o home day.

### Verificação
28 asserts nos dois apps, incluindo `renderHomeDay` sem erro.

---

## Auditoria completa (2026-08-19.07 a .10)

### 3 furos na fronteira de troca — erro meu do porte anterior
Portei `progressSessions` com a fronteira, mas `detectPlateau`, `weeksOnExercise` e `inferLoadStep` continuaram lendo `ST.logs` direto. Depois de "Troquei", o app seguia vendo o histórico do exercício ANTIGO: podia acusar platô na hora, contava semanas desde outro exercício e inferia o passo de carga com pesos que não valiam mais. As três agora passam por `progressSessions`.

### Deload órfão — a sugestão de trocar nunca disparava aqui
`markDeloadDone` ficou sem chamador quando o botão virou "Semana leve". `lastDeloadWeek` só era gravado pelo `autoDetectDeload`, que exige queda a ≤60% da média — e o corte do mesociclo aqui dá **61%**, então nunca gravava. Como `shouldSwapExercise` exige deload feito, **a troca de exercício jamais era sugerida neste app**. Corrigido com `registrarDeloadEmCurso()`.

Também saiu a rede de calendário de 7 semanas do `needsDeload`: era de quando este app não tinha mesociclo. Agora a semana 4 já é leve por construção.

### Card do exercício reordenado
Nome → séries/reps/descanso → **Meta** → aquecimento → campos → descanso proeminente → "Como fazer" recolhido (foto, técnica, vídeo, editar). O botão de descanso não aparece em cardio. Estado do "Como fazer" em variável, não `<details>` (o `render()` ao marcar série perderia o aberto).

**Rolagem por sessão: 7,9 → 5,3 telas**, medido no app publicado.

### Autorregulação por recuperação
Uma pergunta ao concluir o treino (**Ainda pesado · Normal · Leve**), em `ST.meta.rec` por data. **Assimétrico**: só segura volume, nunca adiciona além do planejado. 2+ "ainda pesado" em 9 dias suprime o +1 do acúmulo (88→82). `fadigaGlobal` fica mais sensível (limiar de travados 50%→35%). **Vale mais aqui: em déficit a recuperação é pior.**

### Verificação
48 asserts nos dois apps + verificação visual no app publicado.

---

## Foco configurável e auditoria de treino (2026-08-19.11 a .13)

### Foco configurável
`MG_PRIORITY` era um literal: `{gluteo:true, gluteo_med:true}`. Não havia como ela mudar de objetivo sem editar o HTML. Agora é derivado de `ST.meta.foco`, com tela na aba Mais: cada grupo gira entre FOCO → apoio → manutenção → nada. Padrão do programa: glúteo e glúteo médio em foco, quadríceps e posterior de apoio.

**Bug grave pego pelo teste:** eu chamava `recalcPrioridades()` no topo do arquivo, antes da declaração de `ST` (TDZ) — **o app não daria boot**. A chamada foi pro boot, antes do 1º render.

### Faixas 12-20 → 12-16
Largura da faixa = semanas até o app mandar subir carga (+1 rep/sessão, 1×/semana). Das 12 faixas em 12-20, **quatro eram a cadeira abdutora** — glúteo médio, o foco nº 1 dela. O objetivo principal era o mais lento do programa. As outras: 5 panturrilhas e 3 elevações laterais. Média: 4,6 → 3,9 semanas.

Evidência: hipertrofia equivalente numa faixa ampla de reps desde que perto da falha (Schoenfeld 2017; Lasevicius 2018).

### Auditoria do programa — achados NÃO aplicados (decisão do Lucas)
O Lucas pediu pra não mexer no treino dela; ficam registrados:

1. **Tríceps tem 0 séries diretas** (meta interna do app: 4). Só 3 fracionadas de compostos. O programa contradiz a própria meta.
2. **Costas: 6 séries em 1×/semana.** Todo o superior cabe no dia C. A evidência favorece dividir a mesma dose em 2 sessões (Schoenfeld 2016). É o achado de maior peso, e o que mexe mais na estrutura.
3. **Panturrilha: 9 séries contra meta de 6**, em 3 dias, sem ser foco. Mais volume que costas.
4. **Isolador antes de composto em 3 dos 4 dias** (extensora antes do sumô; flexora antes do coice e do búlgaro). Pode ser pré-exaustão deliberada — não tratar como erro sem confirmar a intenção.
5. **Quadríceps 13 × glúteo 11**, com glúteo sendo o foco. Só observação: já houve um erro de leitura meu nessa direção antes (ver a retratação de 2026-08-19.01).

Ordem sugerida se ele liberar: tríceps → panturrilha → costas 2×/semana. A ordem dos exercícios só depois de confirmar a pré-exaustão.

---

## Auditoria geral (2026-09-29.01)

Varredura mecânica dos dois apps, não no olho: função sem chamador, campo de `ST.meta`
gravado e nunca lido, divergência entre os apps em função de motor que deveria ser igual,
invariantes em tempo de execução, e render de todas as telas com dado sujo.

**Limpo:** zero função morta nos dois. Das 48 funções de motor comparadas, 37 são byte a byte
iguais e as 10 diferenças são todas legítimas (guarda de cardio, concordância de gênero,
programas diferentes). `suggestNext`, `progressState` e `sincronizarNuvem` sem divergência de
lógica. Nenhum `mg` sem rótulo, nenhuma faixa de reps mal interpretada, `exId` único por dia,
`dayEx` nunca perde nem duplica exercício, `exSets>=1` em toda fase.

### F1 · registro de sessão sem data derrubava a aba Corpo (os dois apps)
A guarda de boot conferia que `ST.session.history` era ARRAY, nunca o shape de cada registro.
Um registro sem `date` mata `renderCorpo` em `r.date.slice(5)` — aba inteira em branco. É o
MESMO furo que a foto sem `date` e o `bw` com `kg` string já tinham dado; `session.history`
ficou de fora das duas vezes. Agora a guarda **recupera a data pelo `endAt`/`startAt`** quando
dá e só descarta o que não tem conserto — nunca joga a lista fora. Os dois pontos de render
também deixaram de confiar (`String(r.date||'')`). A fusão de backup já filtrava por `it.date`;
o furo era o storage local.

### F2 · `REST` não tem `cardio` (era latente, virou alcançável)
`REST = {comp, iso, core}`. O programa dela tem `t:'cardio'`, e `toggleDone` lia `REST[t]` sem
fallback: marcar a bike abriria um descanso com o valor ANTERIOR do timer e chamaria o Atalho
do iPhone com `NaN`. Era inalcançável só porque o cardio é o último exercício do dia — **e a
reordenação que subi em 26/09 tornou alcançável**. Guarda `if(_rest>0)` nos dois apps.

### F3 · o modelo de duração dela subestimava 6 a 18 min por treino
`exMinutes` era diferente nos dois apps: o dela não contava as 2 séries de aquecimento dos
compostos nem dobrava o trabalho unilateral ("por perna"). Unificado no modelo dele, que é o
completo, e portado o `paceFactor` — que calibra a estimativa pela mediana da duração REAL das
sessões e não existia no app dela. Novos: `cardioMinutes(e)` (a bike é tempo fixo, não série)
e `dayMinutes(d)` (peso calibrado + cardio). Números reais depois da correção:

| | A | B | C | D | média |
|---|---|---|---|---|---|
| dele (só peso) | 68 | 73 | 68 | 75 | **71** |
| dela (peso + bike) | 72 | 85 | 82 | 89 | **82** |

O estimador antigo dela dizia 67/70/71/71 — é de onde vinha a impressão de que as durações
batiam. **Não batem: os treinos dela são ~11 min mais longos.** Fechar isso exige mexer no
programa de alguém, então fica como decisão do Lucas (ver "Pendências").

### F4 · `bloco`/`blocoDesde` mortos no app dela
Blocos de ênfase são conceito do app DELE. No dela nada lê esses campos — só viajavam no
backup. Removidos da fusão de meta. (Espelho do `mesoDesde`, que era o contrário: lido lá,
morto aqui, corrigido em 26/09.)

### F5 · mover o cardio pra antes dos pesos passava em silêncio
A regra do próprio programa dela é bike SEMPRE depois. Com a reordenação isso virou possível
num toque. O app não bloqueia — é o treino dela — mas o painel agora avisa.

26 checagens novas em `tools/tests/t_audit.js`, uma por achado.

### Defeito de processo (de novo)
O script de patch escreveu o arquivo dela só no fim do laço e um `sys.exit(1)` descartou em
silêncio tudo que já tinha dito "ok" — **a mesma armadilha de 28/09**, anotada e repetida.
Agora o padrão é `edita(old,new,label)` que **grava a cada substituição**. Conferir paridade
dos dois arquivos continua obrigatório depois de todo patch em par.

---

## Peso e reps subindo juntos — bug meu, corrigido (2026-09-28.01)

O Lucas viu a meta mandar subir a carga E as repetições ao mesmo tempo, e estranhou. Ele está
certo: na dupla progressão o peso só sobe **quando as reps voltam pro piso da faixa**. Subir
os dois juntos é prescrição impossível. Dois defeitos meus, os dois de 26/09, na feature de
ordem/troca. O fluxo normal (`suggestFrom`) nunca esteve errado.

**1 · o guard olhava a coisa errada.** Em `ajustePosicao`, o ramo "hoje você está mais
descansado" tinha `if(base.reps>=rng.max) return null` pra dizer "já é subida de carga, não
mexe". Mas depois de uma subida de carga as reps JÁ estão no piso — o guard nunca disparava, e
o ajuste somava o topo da faixa em cima do peso novo: **"22,5kg × 16" onde o certo era
"22,5kg × 12"**. O teste certo é `base.kg > base.de`.

**2 · o índice de fadiga era contaminado pela fase do mesociclo.** `fadigaAte` usava
`exSets()`, que soma +1 na semana de acúmulo e corta pela metade no deload. Resultado: a MESMA
posição dava `f` diferente conforme a semana, e o app concluía "hoje você está mais
descansado" **sem ninguém ter mexido em nada** — bastava a sessão de referência ser de uma
semana de acúmulo. Agora usa `setsBase(e)`, as séries planejadas do programa: o índice mede
ORDEM, e ordem não muda com a fase.

O carimbo ganhou versão (`fv:2`). Os poucos `f` gravados entre 26 e 28/09 usaram a fórmula
contaminada; sem versão eles seguiriam mentindo pra sempre. `fadigaDaSessao` só confia em
`f` quando `fv>=2`, senão cai no palpite da ordem padrão.

**Trava de invariante.** `travaDuplaProgressao(sug, e)` na saída de `suggestNext`: se a meta
sobe a carga (`kg > de`), as reps voltam pro piso, ponto. Não é a correção — é a rede, pra que
nenhum ajuste futuro consiga violar isso em silêncio.

`tools/tests/t_meta.js`: **540 metas varridas no app dele e 468 no dela** (todo exercício ×
base/acúmulo/deload × piso/meio/topo da faixa × ordem normal e invertida), nenhuma sobe peso e
reps juntos; mais a prova de que a fadiga da posição é idêntica nas três fases, e de que
adiantar um exercício que já ia subir carga mantém o piso em vez de somar reps.

**Dois defeitos de processo aprendidos aqui**, ambos já corrigidos:
- o script de patch escrevia o arquivo só no fim do laço; um `sys.exit(1)` no penúltimo passo
  descartou em silêncio tudo que já tinha dito "ok" pro app dela. Os dois apps ficaram
  divergentes por alguns minutos e só o teste pegou. **Conferir paridade dos dois arquivos
  depois de todo patch em par.**
- o `D(n)` do harness usava `toISOString()` (UTC) enquanto os apps usam data LOCAL: depois das
  21h no Brasil os testes de data falhavam sozinhos. Agora é data local.

---

## Semana parada é a semana leve (2026-09-26.02)

Pergunta do Lucas: 7 dias viajando, sem academia. "O app vai entender isso como?"

O que já estava certo: **carga não muda** (`fatorVolta` só age a partir de 15 dias — força se
mantém bem até ~2-3 semanas, McMaster et al 2013), a pausa **não cria sessão travada**, e
`autoDetectDeload` já marcava a semana vazia como semana leve.

O que estava errado: o relógio do mesociclo era **calendário puro**. Uma semana de viagem
avançava a fase sem nenhum estímulo — e quem viajasse na véspera da semana 4 emendava DUAS
semanas fracas, a viagem e o deload, sem precisar de nenhuma das duas. Fadiga é o que se
acumula treinando, não o que o calendário marca.

**Regra nova:** 7+ dias sem nenhuma série marcada (academia OU casa), tendo treinado antes,
re-ancora o mesociclo em hoje — a volta é **semana 1, volume de base**. Uma vez por pausa
(guarda pela data do último treino), com card explicando na tela e **Desfazer** num toque. O
bloco de ênfase não é tocado: ele mede meses de programa, não fadiga da semana.

**O mesociclo dele ganhou âncora própria.** Era derivado de `blocoSemana()`, então não havia
como recomeçar o ciclo sem mexer no bloco de 12 semanas — e `ST.meta.mesoDesde` ficava
gravado, sincronizado entre aparelhos e **nunca lido** (campo morto; o app dela sempre leu).
Agora os dois usam `mesoDesde`. A migração semeia uma data que reproduz EXATAMENTE a semana
que o relógio antigo daria hoje: ninguém muda de fase por causa de um deploy — 4 checagens
cobrem as 4 semanas possíveis.

36 checagens em `tools/tests/t_pausa.js`, incluindo: treino em casa segura o relógio (não é
pausa), reabrir o app não re-ancora de novo, desfazer sobrevive ao reload.

---

## Mudança grande de carga não é regressão (2026-09-26.01)

Pergunta do Lucas: "e se eu ver que tenho feito o exercício errado e preciso diminuir a carga
pra fazer certo?". Fui olhar e o app fazia a coisa errada. `travadas` e `abaixo` comparavam a
sessão nova com a anterior sem saber que a base de carga tinha mudado, e `detectPlateau` virava
verdade — então **corrigir a execução podia terminar com o app mandando TROCAR o exercício**.
O caminho pra CIMA já estava certo (cai em `tentando`: "carga nova, agora é chegar no mínimo").

`quedaDeliberada(a,b,e,id)`: a carga caiu **um degrau ou mais E ao menos 8%**, e as reps
ficaram **dentro da faixa**. Quem regrediu de verdade cai nas reps junto — esse caso continua
sendo tratado como antes, de propósito. Com os dois sinais:
- estado novo **`recomecando`**: "carga menor, com as reps dentro da faixa — tratei como
  escolha sua, não como retrocesso"; aparece só na sessão da virada
- `travadas`, `abaixo` e `detectPlateau` **param na fronteira**: o que veio antes é outra base
  de carga e não conta mais como "você travou"
- botão **"Foi de propósito — recomeçar daqui"** → `recomecarProgressao(id)`, que grava
  `ST.meta.swapAt[id]=today()` (o mesmo mecanismo do "Troquei"). O histórico fica guardado;
  só para de mandar no conselho.

A meta seguinte já partia da carga nova sozinha (`refSession` ancora na última sessão), isso
não precisou mudar.

30 checagens em `tools/tests/t_carga.js`, incluindo os contra-exemplos que importam: queda
pequena (oscilação de equipamento) não vira "de propósito", e queda **com as reps despencando**
continua sendo lida como regressão.

---

## Ordem do dia e troca de exercício (2026-09-26.01)

Pedido do Lucas: mudar a ordem do treino quando o aparelho está ocupado, trocar um exercício
por um equivalente mapeado, **escolher se a mudança é só do dia ou permanente**, poder voltar
atrás — e o app recalcular a carga, porque puxar pro início um exercício que se faz no meio
muda o que dá pra levantar. Feito igual nos dois apps.

### As duas camadas (nenhuma toca o programa)
```
ST.meta.plan.ord[escopo][dia] = [id,...]                       ordem PERMANENTE
ST.meta.plan.tr[escopo][id]   = {n,s,r,t,mg,cue,key}           troca PERMANENTE
ST.meta.plan.hoje = {data, ord:{dia:[id,...]}, tr:{id:{...}}}  SÓ HOJE
```
`escopo` é `'p'` no app dele e `_progMode()` (`academia`/`casa`) no dela. A camada de hoje
**expira sozinha**: `data !== today()` é simplesmente ignorada, sem varredura nem limpeza —
mesmo padrão do `ST.meta.shortDays`. `dayEx(d)` é o único leitor: aplica ordem e troca sobre
`dayExBase(d)` e é o que a tela E o motor consomem. Id que a ordem gravada não conhece
(exercício novo numa atualização) **não some nem vai pro fim**: ancora logo depois do vizinho
conhecido anterior.

### O substituto tem histórico próprio
A chave de log vira `a_2~leg_press_45` (`exId(d,i)` devolve isso; `idBase()` desfaz). Carga de
leg press não entra na progressão do hack squat, e **desfazer devolve o histórico original
intacto** — que é o que "poder voltar atrás" exige. O id BASE nunca muda: é ele que ancora
nota, foto, volume e ordem. `exDoLog(id)` resolve a chave de volta pro exercício certo, e é
o que o volume semanal usa (as séries contam nos músculos do SUBSTITUTO).

### A inteligência de posição
Simão et al 2012 (revisão de ordem de exercícios, Sports Medicine): o que vem depois rende
menos, e a queda é maior quando o que veio antes usa os mesmos músculos. Sem tratar isso,
adiantar um exercício faz o app subestimar a carga e **atrasar produz "travado" falso** — que
é justamente o gatilho da sugestão de trocar de exercício.

Índice de fadiga acumulada até a posição `i`: `Σ séries(j) × (sobreposição(j,i) + 0.15)`. A
sobreposição soma os músculos em comum com teto 1; o 0.15 é a parcela sistêmica que qualquer
série cobra. **Músculos entram por FAMÍLIA** (`peito_sup` + `peito_med` → `peito`) — sem isso
supino inclinado contaria fadiga zero pro supino reto, que é o caso mais comum de todos.

Cada sessão passa a gravar `f` (fadiga) e `p` (posição) em `upsertToday`. Sessão antiga sem
carimbo cai em `fadigaPadrao()`, a ordem padrão do programa — que é literalmente onde ela foi
feita, porque antes desta feature não havia como reordenar.

`ajustePosicao()` recalcula a meta comparando a fadiga de hoje com a da sessão de referência.
**Não inventa porcentagem**: mexe na faixa de reps (que é o que a dupla progressão mede) e só
num degrau de carga quando a diferença é grande. Limiar de 1 (uma série de trabalho
equivalente) pra não reagir a ruído; 3 pra "diferença grande".
- mais cedo, no meio da faixa → meta mira o **topo** da faixa
- mais cedo, já no topo → **nada muda**, a regra normal já manda subir a carga
- mais tarde, e a regra ia subir a carga → **segura a carga**, mantém no topo
- mais tarde, diferença grande → **um degrau abaixo**, piso da faixa
- volta de pausa manda mais que posição (comparar com uma sessão de meses atrás é problema maior)

E a proteção que importa: `detectPlateau`, o contador `travadas` e o contador `abaixo`
**pulam a sessão feita fora da posição habitual** (|f − mediana| ≥ 1.5), do mesmo jeito que já
pulavam a sessão leve de deload. Sem isso, adiantar um exercício duas vezes fazia o app mandar
trocar um exercício em que a pessoa está progredindo.

### Alternativas mapeadas
`altsDe(e)`. No app dele vêm da tabela curada `EXERCISE_ALTERNATIVES` (cobre os 30 exercícios),
herdando séries/reps/tipo/músculos do SLOT — é um equivalente pra mesma vaga. No dela vêm do
`EX_BANK` filtrado pelo **músculo principal com chave EXATA**, com a prescrição do banco.

Duas armadilhas pagas no caminho:
- usar a FAMÍLIA pra filtrar alternativa oferecia agachamento sumô como equivalente da cadeira
  abdutora (`gluteo_med` → `gluteo`). Família serve pra fadiga, não pra substituição.
- exigir só "tem esse músculo" dava desenvolvimento de ombro como equivalente da elevação
  lateral (`ombro_lat: 0.5`). Agora o candidato precisa ter o músculo como **principal** —
  sem equivalente honesto, não oferece nenhum (é o caso do cardio).
- tratar prefixo de nome como "mesmo movimento" foi PIOR: matava "Elevação lateral na polia"
  como alternativa da "Elevação lateral" e as três panturrilhas do app dele. Trocar o
  EQUIPAMENTO é exatamente o ponto quando a máquina está ocupada. Ficou só igualdade depois
  de normalizar (tira acento, caixa e o sufixo entre parênteses), que já resolve o caso real
  de "Rosca martelo (acessório)" oferecendo "Rosca martelo".

### UI (só acrescenta, não move nada)
- botão ⇄ no canto superior ESQUERDO da foto de cada exercício (o PR badge fica no direito)
- painel: escopo **Só hoje | Sempre** (padrão: só hoje) · **Fazer agora** (joga pro lugar logo
  depois do último exercício já marcado — é o gesto do aparelho ocupado, um toque) · ↑ Subir /
  ↓ Descer · lista de equivalentes · **Voltar pra \<exercício original\>**
- marca no card: "1º hoje · de costume 4º" / "No lugar de X · só hoje"
- faixa no topo do treino: "Hoje: ordem trocada · **Desfazer hoje**" e/ou "Sempre: ordem
  personalizada · **Restaurar padrão**"

### Sincronização
`fundirBackup` funde `plan.ord` e `plan.tr` (permanentes — é preferência de programa, os dois
aparelhos têm que mostrar o mesmo treino), local vence e o remoto preenche buraco. A camada
`hoje` só entra se for de hoje e não houver nenhuma local — um treino começado no outro
aparelho continua igual.

### Verificação
94 checagens novas (`tools/tests/t_ordem.js`): escopo, reversão, ordem parcial com id
desconhecido, chave de log do substituto, histórico preservado nos dois sentidos, carimbo de
posição, meta recalculada nos dois sentidos, travado falso evitado **com controle** (a mesma
queda na posição de sempre continua acusando travado), volume semanal no músculo do
substituto, fusão do plano pelo backup, e a ordem efetiva valendo pra auto-conclusão do
treino. 234 no total nos dois apps. Conferido na tela nos dois (painel, faixa e marca).

---

**Banco de substitutos ampliado (não é mudança de treino):** 7 variantes de EQUIPAMENTO no
grupo "Superiores (acessório)" do `EX_BANK` (crucifixo na máquina, supino inclinado na
máquina, desenvolvimento na máquina, elevação lateral na polia e na máquina, remada curvada
com halteres, rosca scott). O programa dela NÃO mudou — elas existem só como opção de troca
quando o aparelho está ocupado, porque peito, ombro e lateral tinham uma opção só e ficavam
sem equivalente nenhum.

## Adaptação ao iPhone + sincronização entre aparelhos (2026-09-19.01)

A Priscila passou a usar iPhone. Pedido: funcionar 100% no iPhone, sincronizar nos dois aparelhos, replicar as funções do app dele (em especial o timer) e migrar todos os dados.

### Timer nativo via Atalhos — de volta
Removido em 2026-09-02.01 (`b507dac`) porque ela era Android. Portado de novo do MeuTreino, idêntico: `isStandalone`, `invokeExternalScheme` (âncora `target=_blank` sintética no mesmo gesto — `location.href` com `shortcuts://` é bloqueado em PWA standalone), `maybeInvokeShortcutTimer` (**tem que ser a PRIMEIRA ação do gesto** no `toggleDone`, antes do `openTimer`), `updateShortcutLink`, `markShortcutInvoked`, `toggleShortcutTimer`, `setShortcutName`, `testShortcutTimer`. Link `#shortcutLink` no overlay do timer, CSS `.shortcut-link`, seção "Timer nativo do iPhone (via Atalhos)" na aba Mais antes de "Worker". Nome padrão do Atalho: **`TreinoElaTimer`** (dele é outro nome; não colidem no mesmo iPhone). Convive com o caminho Android (`scheduleTimerNotification`/`TimestampTrigger`): cada um só dispara onde há suporte.

O Atalho no iPhone dela: app Atalhos → novo → ação **"Iniciar timer"** com duração = **Entrada do atalho** (segundos) → nome `TreinoElaTimer`. Depois em Mais → Timer nativo → ligar e "Testar".

### Push em aparelho novo (portado do `cf6424e` dele, 14/09)
`subscribeForPush` cancelava só se não houvesse assinatura; existindo, reenviava a MESMA — num aparelho novo/restaurado republicava o endereço morto. Agora cancela a antiga e cria nova sempre. `sw.js` ganhou `pushsubscriptionchange` (reassina e deixa em cache `push-pendente`; `subirAssinaturaPendente` na página empurra pro Worker no boot e por postMessage). `activate` do SW poupa o cache `push-pendente`. Dica de "bloqueadas" passa a citar Ajustes → Notificações no iPhone.

### Ícone
`apple-touch-icon.png` era byte a byte o do app dele (fork). Regerado do maskable dela (fundo rosa `F6EBEB`, 180px) — na tela de início do iPhone fica igual ao ícone que ela já via no Android. Os meta tags iOS (`apple-mobile-web-app-capable`, status bar, `viewport-fit=cover`, safe areas) já existiam. O banner A2HS continua desligado por decisão antiga (`maybeShowA2HSBanner` retorna) — a instrução de instalar vive no rodapé da aba Mais, agora com iPhone primeiro.

### Sincronização entre aparelhos
Mesmo módulo do MeuTreino, portado junto — **a descrição completa está no HANDOFF dele, seção "Sincronização entre aparelhos (2026-09-19.01)"**. Resumo do que é específico daqui:
- namespaces: `?app=treinoela` (dados) e `?app=treinoela_fotos` (pixels).
- `prog` (programa editável, objeto iterado por chave — não dá pra pôr `_m` dentro): carimbo em `ST.meta.progM`; na fusão o mais novo vence, sem carimbo local vence. **`{}` vazio não conta como "entrou"** — contava, e os dois aparelhos ficaram se re-enviando em loop (pego no teste de repouso).
- `photoCfg` está no conjunto que marca sujo.
- Foto: `photoDBGet/Put/Delete`, ângulo padrão `'frente'`. Ids já eram `uid()` com sufixo aleatório — sem colisão.
- **Regra de conflito**: mesma sessão editada nos dois → vence quem sincronizou por último. Apagado num aparelho some do outro (lápide). Nada mais é apagado na fusão.

### Migração Android → iPhone (procedimento)
1. **No Android** (app atualizado pra 2026-09-19.01 — abrir, esperar, se precisar Mais → Atualizar agora): Mais → Backup na nuvem → **Enviar agora**. O toast diz "dados + N fotos".
2. **No iPhone**: Safari → `https://lucasrobertoooo.github.io/meu-treino-ela/` → Compartilhar → **Adicionar à Tela de Início**. Abrir pelo ícone (não pelo Safari — push e Atalho só funcionam instalado).
3. Mais → Worker: colar a **mesma URL e o mesmo token** do app dele. Ao salvar o token o app puxa sozinho e mostra "Sincronizado: N registros do outro aparelho". Conferir Treinos (histórico), Corpo (pesagens, medidas, fotos).
4. Mais → Notificações → ativar push (nova assinatura deste aparelho). Mais → Timer nativo → criar o Atalho `TreinoElaTimer` e testar.
5. O Android pode continuar em uso: tudo que ela gravar num aparelho aparece no outro ao abrir. Sem rede o app trabalha normal e sincroniza na próxima abertura.
6. Fotos: o Worker aceita 20MB por snapshot desde 19/09 (≈150 fotos de 800px). Acima disso as mais antigas ficam só no aparelho de origem — Exportar fotos → Importar cobre.

### Verificação
Suíte reconstruída (a do scratchpad anterior se perdeu) e versionada em `MeuTreino/tools/tests/` (cobre os dois apps): 46 regressão + 52 cenário de dois aparelhos + 34 conflito/lápide + 8 teto adaptativo, nos dois apps, todos passando. Sintaxe OK. Não testado em iPhone físico nesta sessão — o Atalho e o push exigem o aparelho dela.

---

## Auditoria 2026-09-09 (5 agentes, 4 levas — .01 a .05) + textos (.06, .07)

Resumo do que está detalhado nos commits `528df81`, `95ae931`, `65641f7`, `326c454`, `38df245`, `e21cdf0`, `cc3bdc2`:
- **Motor**: semana leve virava "travado" (grave aqui: deload automático a cada 4 semanas). Corte da volta de pausa anulado pelo arredondamento (floor + ≥1 degrau). Sessão abandonada contava como treino (`sessionTop` exige check). `fadiga` antes de `travado-passo` — invertido. `parseRange` marca tempo ("30-45s" do agachamento na parede) e livre ("máx" da flexão) — eram lidos como reps. `carga-alta` sem saída no degrau mínimo.
- **Dados**: UMA sessão malformada apagava o exercício inteiro (guarda de shape do boot + `fundirBackup` aceitando `{date, cmt}`) — agora só a sessão cai. Restaurar backup antigo deixava histórico invisível (chave posicional; remapeia na entrada derivado de WK_GYM/WK_CASA). `session.history` e `measureCfg` nunca eram fundidos (campo restaurado ficava mudo, rótulo remontado sem cedilha). Sessão de ontem sem check era apagada. Guarda numérica morta (`isFinite(num(v))`) → qualquer texto virava medida. Foto sem date/id derrubava Corpo.
- **UI/Android**: botão voltar fechava o app com modal aberto → pilha `_camadas` (timer, editar exercício, comparar fotos). Notificação de descanso em TRÊS caminhos com tags diferentes → unificadas. "Atualizar agora" prova rede antes de limpar. Escaping (kg, reps, RIR, placeholders, chave de medida). Graviton na categoria "posterior de coxa" do EX_BANK; face pull/YTW/wall slide contavam como deltoide lateral (→ costas). Mini-band em casa mostrava a cadeira abdutora (4 chaves → sem foto). Ícone maskable de verdade com fundo rosa.
- **Textos** (.06/.07): `cue` volta pro card; os 30 reescritos com mediana 61 caracteres e um ponto-chave em `<em>`, referências comprimidas (JOSPT 2019, Maeo 2021).

---

## Backup na nuvem (2026-08-19.14)

Mesmo módulo do MeuTreino. ~~Envia sozinho no máximo 1× a cada 6h quando há treino do dia~~ (**substituído em 2026-09-19 pela sincronização entre aparelhos — ver acima**); o Worker guarda os 5 últimos snapshots.

**A restauração funde, não substitui**: `fundirBackup()` só acrescenta o que falta, então uma cópia da nuvem mais velha não apaga sessão nova. `meta` fica de fora (preferências do aparelho).

**Adaptação daqui:** `ST.prog` (o programa editável, que o app dele não tem) só é aceito da nuvem se localmente estiver vazio — o programa do aparelho vence.

**Separacao por app:** este app manda `?app=treinoela` e o dele manda `?app=meutreino`. Podem dividir o MESMO Worker sem um sobrescrever o outro — separar por token nao resolveria, porque compartilhar worker significa compartilhar o `SHARED_TOKEN`.

**Este app NAO tem `push-worker` proprio** — o diretorio so existe no MeuTreino. Mas tem o cliente completo de push (vapid-key, subscribe, schedule, cancel, test) e o setter de `workerUrl`, entao ele aponta pro Worker DELE. Era exatamente o caso de colisao que a separacao por `?app=` resolve: mesmo Worker, mesmo `SHARED_TOKEN`, backups separados.

**Precisa do Worker configurado** na aba Mais, em *Notificações do descanso* (mesma config do push, e pode ser a mesma URL e o mesmo token do app dele). Sem isso o card explica e o backup automático fica desligado.

24 asserts com Worker falso.

---

## Auditoria de longo prazo (2026-08-19.15 a .17)

### A tabela de alternativas era a DELE
`EXERCISE_ALTERNATIVES` tinha sido copiada do MeuTreino e nunca adaptada: **26 chaves apontavam pra exercícios que ela não faz** (supino inclinado halter 30°, tríceps francês...) e **17 dos 26 exercícios dela não tinham alternativa nenhuma**. Quando o app dizia "considere trocar", não tinha o que sugerir em 65% dos casos.

Reescrita pro programa dela, com três critérios: mesmo músculo-alvo; preferência pela versão mais alongada (Wolf et al 2023); e tudo amigável ao joelho — nada de agachamento profundo livre nem impacto, seguindo a linha JOSPT 2019 que o app já adota. Resultado: 0 exercícios sem alternativa.

### Volta de pausa
Mesmo achado do app dele: depois de meses parado, o app sugeria subir a carga da última sessão. `fatorVolta(id)`: até 14 dias nada muda; 15-28 repete a carga no piso da faixa; 29-90 corta 10%; 90+ corta 25%. Vira o estado `volta`, com aviso no card, e some na primeira sessão registrada.

### Verificado
Simulação de 12 meses (1.352 sessões, 245 kB) sem quebrar; casos-limite (pausa de 8 meses, virada de ano, estagnação, dado sujo, data futura) todos resistem; 0 exercício sem `cue`, 0 grupo muscular inválido, 0 id duplicado, 0 faixa malformada.

*Limitação da checagem estática:* ela lê só o programa de academia (`WK`), não o `WK_CASA` — chaves de alternativa para exercícios de casa aparecem como "órfãs" sem serem.

---

## Medida invisível (2026-08-19.18)

Mesma correção do MeuTreino: medida importada com campo fora de `MEASURE_FIELDS` era gravada e **nunca aparecia** — não listava, não entrava no gráfico, não comparava. `registrarCamposDesconhecidos()` transforma campo numérico desconhecido em customizado, com rótulo legível. Roda no import, na restauração da nuvem e no boot.

**Diferença que quebrou na primeira tentativa:** aqui os campos customizados vivem em `ST.measureCfg.custom`, NÃO em `ST.meta.customMeasures` como no app dele. Escrever no lugar errado deixava o campo invisível do mesmo jeito (o `allMeasureFields` daqui não lê `meta`) e **duplicava a cada boot**, porque nunca entrava no conjunto de conhecidos. Pego no teste.

20 asserts nos dois apps.

---

## Auditoria de código (2026-08-19.19)

### O achado grave: não dava pra configurar o Worker
`setWorkerUrl` e `setWorkerToken` existiam e **nunca eram chamadas** — não havia campo nenhum na interface. A seção *Notificações do descanso* só tinha `enableNotifications()` e o PAT do GitHub. Ou seja: o backup na nuvem que eu tinha acabado de portar era **impossível de ligar neste app**, e o card ainda mandava configurar numa seção que não tinha os campos.

Criada a seção **Worker (push e backup)**, com os dois campos e um selo de estado ("✓ Configurado" / "Falta preencher"), logo acima do card de backup. Texto do card corrigido pra apontar pra ela.

### Comentário que contradizia o código
O bloco do banco de exercícios afirmava *"(logs continuam posicionais)"* — falso desde a migração pra id estável: `exId` devolve `ex.id`, então o histórico segue o exercício, não a casa dele. Corrigido, com a nota do que mudou.

### Código morto
Removidas 4 funções definidas e nunca referenciadas: `toggleSessionPauseResume`, `plannedWeeklyVolume`, `exHasOverride`, `markDeloadDone`. Pausar/encerrar seguem acessíveis pelo despachante `act`.

**Limpo:** 0 função duplicada, 0 handler quebrado, 0 chave de storage sem uso.

---

## Pendências (precisam de decisão do Lucas)
- ~~Metas nutricionais~~ **resolvido em 2026-08-19.01** (1550/130/145). Confirmar os números com ela e ajustar pelo ritmo real depois de 2-3 semanas.
- ~~Glúteo médio ausente no dia D~~ **resolvido em 2026-08-19.02** — `d_abd` (cadeira abdutora 3×12-20) entrou em D. Glúteo médio 8→11 séries, 2→3 exposições.
- ~~Cadeira extensora em A e B consecutivos~~ **decidido em 2026-08-19.02: fica como está.** Ver § Decisões por evidência.
- **Frequência do superior:** ela **escolheu manter 1x/semana** (2026-08-15). Com isso o dia C passa a ser manutenção, não crescimento, o que é legítimo num déficit. Não reabrir sem ela pedir.
- **Equilíbrio do `WK_CASA`:** dia B tem 52 min contra 68 do C. Proposta pendente: acrescentar concha com mini-band 3×15-20 e bom dia com halter leve 3×12-15 (ambos zero joelho, sobem glúteo médio 8→11 e posterior 8,5→11,5, e emparelham os 4 dias em 63-68 min).
- **Ponte de glúteo** no `WK_CASA` (`b_5c`, `d_5c`): **confirmado que fica** (2026-08-15). Joelho flexionado e parado, carga passa pelo quadril: sem prejuízo pro joelho dela.
- **Sequência A→B:** cadeira extensora aparece nos dois dias, que são consecutivos na rotação.
- **`HOME_SESSIONS`** do fork: remover ou substituir pelos templates dela.
- **`index.html.bak-*`** (9 arquivos, 2,2MB): gitignorados, não vão pro Pages, mas poluem qualquer `grep` na pasta.

---

## Auditoria de código e estrutura (2026-09-02.01)

Escopo: só código/estrutura. O programa de treino **não foi tocado** (os achados de conteúdo do .11-.13 seguem não aplicados, por decisão do Lucas).

### Removido: subsistema de Atalhos do iOS (~4,7KB)
`maybeInvokeShortcutTimer`, `updateShortcutLink`, `markShortcutInvoked`, `invokeExternalScheme`, `isStandalone`, `toggleShortcutTimer`, `setShortcutName`, `testShortcutTimer`, o `<a id="shortcutLink">` e o CSS `.shortcut-link`. O esquema `shortcuts://` é **iOS-only** e ela usa Android — não fazia nada. Pior: a UI que ligava a feature já tinha sido removida antes (as 3 funções de config estavam mortas), mas o disparo continuou no `toggleDone`, **impondo restrição de ordem** ("dispara ANTES de openTimer/audio/wakeLock senão o iOS queima o gesto") em código vivo, por nada.

### Corrigido: push do descanso era inalcançável (mesmo padrão do .19)
`scheduleRemotePush()` é chamado a cada início de timer e `cancelRemotePushes()` em 3 lugares — mas `subscribeForPush()` (a única coisa que grava `ST.meta.pushHash`) **não tinha ponto de entrada nenhum**. Sem `pushHash`, tudo saía por `return` silencioso: infra 100% escrita, 0% alcançável. Adicionados os botões **"Ativar push do descanso"** e **"Testar push"** na seção Worker. É o mesmo tipo de furo que o .19 corrigiu pro backup — vale procurar por mais desses.

### Corrigido: a tela prometia o que não entrega
A copy dizia que o aviso chega "mesmo com a tela apagada ou o app minimizado, porque o alarme é agendado no horário exato" — isso depende de **Notification Triggers**, que o Chrome dela **não tem** (confirmado por diagnóstico no app Meu Cuidado). Agora `notifAlcanceTexto()` diz a verdade conforme a capacidade real: push ligado > Triggers > só com o app aberto (com wake lock, a tela fica acesa no descanso, então o caso comum funciona).

### Corrigido: volume que era somado e sumia da tela
`peito_sup` e `ombro_post` (em `HOME_SESSIONS`, restos do fork) não existem em `MG_LABELS`/`MG_ORDER`. Entravam no total de "Séries esta semana" mas não apareciam em nenhuma barra — o total não fechava com a soma das barras. Remapeados pros baldes que existem (`peito_med`, `ombro_lat`).

### Novo: cardio da semana em MINUTOS (dado que ela já registrava e o app ignorava)
`ST.sleep` e `ST.cardio` eram **write-only**: lidos só pra repopular o próprio input. Sendo perda de gordura o objetivo #1 dela, era o dado mais relevante do app indo pro lixo. `cardioMinutosSemana()` soma as **duas** fontes (input diário `z2min` + série de cardio do treino, onde `reps` = minutos, só as marcadas como feitas) nos últimos 7 dias, contra a faixa 150-300 min/sem (Jayedi 2024). `mediaSonoSemana()` mostra a média das noites registradas. Card novo na aba Corpo.
> Nota: `MG_TARGETS.cardio = 2` conta **série**, unidade que não diz nada sobre dose de cardio. O card novo é a métrica honesta; a barra de série continua porque `MG_ORDER` é estrutura compartilhada.

### Faxina
- 9 arquivos `index.html.bak-*` (2MB) apagados — gitignorados, histórico está no git, poluíam todo `grep` na pasta (pendência antiga do handoff).
- CSS `.star` duplicado consolidado.
- **Zero funções órfãs** no arquivo depois da limpeza (checado por script).

### Verificação
`node --check` do `<script>` inteiro + testes em node das funções extraídas do próprio arquivo: janela de 7 dias, soma das 2 fontes de cardio, set não marcado não conta, exercício não-cardio ignorado, média de sono só das noites registradas. Mais checagem automática de que toda função citada em `onclick/oninput/onchange` existe.

### Não mexi (de propósito)
- **`HOME_SESSIONS`** continua no app (pendência antiga: "remover ou substituir"). É conteúdo de treino, não estrutura — fora do escopo. Só corrigi as chaves `mg` inválidas.
- **Metas nutricionais** default do Lucas — decisão dele, já registrada.

---

## Push do descanso com tela apagada (2026-09-02.02)

O Lucas pediu que o aviso chegue com a tela apagada. **Não precisou de Worker novo** — o `meu-treino-push` dele já implementa `/vapid-key`, `/subscribe`, `/schedule`, `/cancel`, `/test` e `/backup`, e o `sw.js` daqui já tem o listener de `push`. O que faltava era o botão (ver .01) **e um furo de timing no Worker**.

### O furo: o cron de 1 minuto não serve pra timer de descanso
`/schedule` só gravava `pending:<fireAt>:<hash>:<id>` no KV; quem disparava era o cron `* * * * *`. Pra um descanso de 90s isso entrega o aviso com **~30s de atraso médio (até 60s)** — bem depois de ela já ter voltado pra série. O caso de uso principal era justamente o que não funcionava.

**Correção (no `~/Documents/MeuTreino/push-worker`, compartilhado com o app dele):** quando o alarme é curto (≤ 4 min, `PRECISO_MS`), o próprio `/schedule` espera o delta exato em `ctx.waitUntil` e dispara na hora. O cron continua como **rede de segurança** (instância morreu → entrega atrasado, mas entrega).

**Trava anti-duplicata:** a chave do KV virou o lock — os dois caminhos fazem `delete` **antes** de enviar. Se ainda escapar, o `tag: 'meutreino-push'` do service worker substitui a notificação em vez de empilhar.

Testado em node com KV falso: **2ms** de erro no disparo (contra até 60000ms do cron sozinho), cron não reenvia o que o preciso já mandou, e o que sobra sem caminho preciso é entregue pelo cron. Endpoints verificados depois do deploy.

### Pra ativar no aparelho dela (só isso)
1. Aba **Mais** → seção **Worker (push e backup)** → confirmar URL (`https://meu-treino-push.lucasrobertoooo.workers.dev`) e o token.
2. Tocar em **"Ativar push do descanso"** → aceitar a permissão do Android.
3. Tocar em **"Testar push"** (só aparece depois de ativar) → deve chegar em ~5s.
4. Teste real: iniciar um descanso, **apagar a tela** e esperar.

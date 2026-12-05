# Trilha e áudio — bibliotecas livres e rodízio a cada vídeo

Abra no fim do roteiro, quando for propor a trilha e os efeitos. **Regra de partida: cada vídeo recebe áudio novo** — a trilha de um vídeo não repete a do anterior. A skill propõe candidatos novos; baixar continua dependendo de aprovação.

## Protocolo de rodízio (use nesta ordem)

1. **Ver o que já há e o quanto foi usado**: `python3 buscar_audio.py local` (dentro de `../acervo-de-midia/scripts/`; os comandos abaixo também) — lista a pasta de áudio (`$ATIVOS_DIR/audio/`) da menos usada para a mais usada e avisa quando a faixa não tem licença arquivada.
2. **Buscar faixas novas** pelo humor do vídeo (tabela abaixo): `buscar_audio.py buscar "termo" [--tipo musica|sfx] [--sem-atribuicao]`. O script **sorteia a página de resultados** e **descarta tudo que já consta em `registro-de-uso.jsonl`**; rodar de novo traz outras. Só passam CC0, domínio público e CC BY.
3. **Apresentar 3 candidatos** na ficha de entrega: título, autor, duração, licença, se exige crédito, link da página da faixa. Peça aprovação do download. Depois de baixadas (ou sintetizadas com `trilha_sintetizada.py plano`), as candidatas vão **cortadas na duração do vídeo** para o responsável ouvir antes de aprovar o plano (`acervo-de-midia/references/sonoplastia.md` §2).
4. **Baixar aprovado**: `buscar_audio.py baixar URL --id … --fonte … --autor … --licenca … --atribuicao "…" --pagina … --confirmo`. Grava o arquivo em `$ATIVOS_DIR/audio/banco-publico/`, a licença ao lado e a linha em `registro-fontes.jsonl`.
5. **Registrar o uso** quando o vídeo for fechado: `buscar_audio.py usar --arquivo <caminho relativo> --projeto "nome do vídeo" --gancho "fórmula" --tese "…"`. É isso que faz a faixa sair do próximo sorteio — e `buscar_audio.py historico` mostra os últimos vídeos para variar trilha **e** fórmula de gancho.
6. **CC BY**: o crédito é obrigatório no vídeo ou na descrição; o script imprime a linha pronta (e o `usar` repete o lembrete). Ponha o crédito na ficha de entrega.

Reutilizar faixa antiga só se o responsável pedir ou se nada novo servir — e diga isso na ficha.

## Bibliotecas

A coluna **Verificado** diz o que foi conferido na última revisão desta skill; o resto exige ler a licença na página da faixa antes de baixar.

| Fonte | Tipo | Licença e regra | Verificado |
| --- | --- | --- | --- |
| **Openverse** (agrega Freesound, Jamendo e Wikimedia Commons) — `buscar_audio.py` já usa | música e efeito | só filtra faixas comerciais e modificáveis; cada faixa traz a própria licença e o texto de crédito. API anônima, limite diário | sim, consulta ao vivo |
| **Wikimedia Commons** (áudio) — `buscar_audio.py --fonte commons` | música, ambiente | CC0, CC BY ou domínio público, por arquivo | sim, consulta ao vivo |
| **Freesound** | efeito, ambiente, loops | **CC0** (livre) e **CC BY** (crédito) servem a vídeo comercial; **CC BY-NC não** | sim (FAQ) |
| **Pixabay Music e Sound Effects** | música, efeito | Content License: uso comercial e modificação sem crédito obrigatório; **proibido** vender/redistribuir a faixa sozinha e usar marca/som como marca registrada. Sem API de música: busca manual no site | sim (resumo da licença) |
| **Mixkit** (Envato) | música, efeito | licenças próprias "Stock Music Free" e "Sound Effects Free"; fontes secundárias dizem uso comercial sem crédito | **não** — a página de termos não abriu; leia na faixa |
| **YouTube Audio Library** | música, efeito | só no YouTube Studio; faixas marcadas "atribuição necessária" pedem crédito na descrição; a garantia contra reclamação automática **vale para o YouTube**, não para Instagram/TikTok | sim (ajuda do YouTube); uso fora do YouTube por fonte secundária |
| **Free Music Archive** | música | licença **por faixa**: CC0 e CC BY servem; **BY-SA** obriga a licenciar o vídeo igual; **BY-ND não serve** (sincronizar com vídeo é derivação); **NC não serve** | sim (guia de licenças) |
| **Bancos de música independente com CC BY 4.0** | música | crédito no formato "Título, nome do autor, site, licença CC BY 4.0", exatamente como o banco pede; licença paga costuma remover o crédito | sim (FAQ dos bancos) |
| **Jamendo** (via Openverse) | música | só as faixas CC BY/CC0 que o filtro deixa passar | sim, via Openverse |
| Catálogo de BGM e biblioteca de SFX da suíte de vídeo instalada (`media-use`, se houver) | música, efeito | termos do catálogo na própria skill | não verificado aqui — use quando já estiver instalado |
| ccMixter, Uppbeat, Zapsplat, Sonniss (pacotes de áudio de jogos) | música, efeito | cada um com regra própria (crédito, plano gratuito, uso comercial) | **não verificados** — só com leitura da licença antes |

**Regras que valem para todas:** "livre de royalties" não quer dizer "sem condição"; a licença **da faixa baixada** é o que vale — arquive-a junto (`-license.txt`), é o que serve para contestar reclamação automática; **não use faixa sem licença arquivada** (uma faixa já existente no acervo sem licença arquivada está nessa situação até alguém arquivar a licença); voz sintética e clonagem de terceiros não entram aqui.

## Escolher a faixa

| Dialeto / momento | Termos de busca (inglês rende mais) | Andamento |
| --- | --- | --- |
| Produto / premium | ambient, minimal piano, soft electronic, cinematic pulse | 70–100 BPM, poucos elementos |
| Editorial / explainer | documentary, investigative, tension, light percussion | 90–110 BPM, base rítmica discreta |
| Tipográfico / social curto | electronic beat, future bass, hip hop instrumental, glitch | 110–130 BPM, batida clara |
| Humor / meme | quirky, pizzicato, ukulele, cartoon | variável, curta |
| CTA / fechamento | uplifting, resolve, hopeful, build and release | pode subir de energia |

**Sincronia com os blocos** (compasso 4/4 = 4 batidas):

| Bloco dominante | BPM que fecha em compasso | Conta |
| --- | --- | --- |
| 3 s | 80 · 160 | 1 compasso a 80 BPM = 3 s |
| 4 s | 60 · 120 | 2 compassos a 120 BPM = 4 s |
| 5 s | 96 · 144 | 2 compassos a 96 BPM = 5 s |

Na fase do roteiro **ninguém ouviu a faixa e as bibliotecas não informam BPM** — então o roteiro registra "BPM: verificar ao ouvir" na ficha. Quem produz mede o BPM da faixa escolhida (ouvindo, ou com `hyperframes beats`/`hyperframes-cli`) e **ajusta a duração dos blocos ao compasso** (é o tempo que se adapta à música, não o contrário). Peça trecho com entrada e final limpos; corte sempre em batida.

## Efeitos sonoros (sfx)

Palavras-chave que funcionam: whoosh, swipe, click, pop, impact, hit, riser, stinger, typing, glitch. Use **poucos**: 1 por transição grande, 1 no clímax, o resto silêncio. Mesma regra de hierarquia dos visuais — efeito em tudo vira ruído. Efeito curto (≤ 20 s) e CC0 sempre que possível, para não carregar crédito.

## Mixagem (heurística de mercado — ajuste de ouvido)

- Trilha **bem abaixo da voz** (referência: ~15–20 dB) e **ducking** quando a voz entra; entrada e saída com fade.
- Meta de loudness para social: cerca de −14 LUFS integrado (praxe das plataformas; confira o guia da plataforma de destino).
- Sem voz, a trilha pode subir, mas **o gancho de áudio** é o primeiro som: nada de intro de 3 s de silêncio.
- Mixagem de fato: skill `media-use`, se instalada.

## O que vai na ficha de entrega

`Trilha: 3 candidatos novos (título · autor · duração · licença · crédito · link) — aguardando aprovação do download` · `SFX: lista curta com momento de cada um` · `Crédito CC BY (se houver): <linha pronta>` · `Faixa reaproveitada? sim/não (e por quê)`.

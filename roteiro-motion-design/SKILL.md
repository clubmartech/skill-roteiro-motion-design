---
name: roteiro-motion-design
description: >-
  Escrever roteiros de animação e motion design minimalista de alto impacto (referência Apple, Vox,
  tipografia cinética) em tabela de 3 colunas — tempo em blocos de 3 a 5 s, áudio/narração e direção
  de arte/motion —, com gancho nos 3 primeiros segundos, ritmo áudio×visual sincronizado e retenção.
  Use para "roteiro de animação", "roteiro motion", "roteiro de vídeo animado", "roteiro de reels/shorts",
  "storyboard", "vídeo animado", "tipografia cinética", "explainer", "vídeo promocional", "VSL",
  "transforma essa ideia em vídeo".
  NÃO use para renderizar o vídeo (`hyperframes`), roteiro com apresentador (skill de roteiro de vídeo do canal)
  nem texto de post (`redacao-editorial`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

# Roteiro de motion design — o áudio e o visual nascem juntos

O roteiro de motion minimalista falha por dois motivos: gancho genérico e imagem que **repete** o que o áudio diz. A saída é sempre uma **tabela de 3 colunas** em que cada linha é um beat — uma ideia, uma frase, um estado visual novo.

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`) e pelo `marca.json` (`MARCA_CONFIG`). Campos que ela usa:
`marca.nome`, `marca.descricao`, `marca.tom_de_voz`, `marca.palavras_evitar`, `marca.config_visual`,
`marca.universos`, `mercado.idioma`, `mercado.paises`, `mercado.moeda`, `mercado.segmento`,
`mercado.jurisdicao_privacidade`, `publico.principal`, `publico.dores`, `publico.nivel`, `oferta.produtos`,
`oferta.preco_e_modelo`, `oferta.provas`, `canais.ativos`, `operacao.repositorio_ativos`,
`operacao.aprovacao`, `operacao.regras_do_projeto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

## Leitura mínima (não abra mais que isto sem motivo)

| Pedido | Abra |
| --- | --- |
| vídeo curto (≤ 60 s) da marca | `references/contexto-narrativa-da-marca.md` (só a linha da persona e o léxico) · o tema em `references/contexto-banco-de-temas.md` · `references/frameworks-de-roteiro.md` (só a seção escolhida) · `references/trilha-e-audio.md` (protocolo) |
| **vídeo promocional**: anúncio, oferta, lançamento, VSL, isca | `references/narrativa-de-oferta.md` (estágio de consciência → crença falsa → equação de valor → gancho, história, oferta) — **substitui** o arco padrão e a escolha de framework |
| anúncio que segue um arco já decupado: **isca de conceito** (25–35 s, dado → virada → conceito com nome → CTA) ou **parábola de oferta** (2–3 min, situação cotidiana → diagnóstico → mecanismo → oferta → a parábola volta) | `references/arcos-de-anuncio-decupados.md` — beats com proporção do tempo, direção que funcionou e portões do arco |
| primeira vez na sessão | + `references/exemplos-de-roteiro.md` (calibra o nível de detalhe) |
| dúvida de ritmo, zona segura ou leitura | `references/ritmo-e-tempo.md` |
| dúvida de verbo, transição, tipografia ou fonte de contraste | `references/direcao-de-arte-minimalista.md` |
| a coluna de direção precisa de cor, fonte, componente ou composição **da marca em vídeo** | `marca.json` e a spec visual de vídeo do projeto (se houver; é o `frame.md` que a HyperFrames lê) · para o que a spec não cobre, `hyperframes` (`references/look.md`) |
| gancho fraco ou série | `references/gancho-e-retencao.md` |
| **história real animada** (Short de 60–90 s com caso real conferido: tipos de história, fonte antes do roteiro, arco, elenco, biblioteca do estilo, loop final) | `references/historia-real-animada.md` |
| **o que cada beat deve fazer sentir** e como isso vira movimento (emoção, arquétipo, herói, coreografia, proporções) | `references/design-de-movimento.md` — ponte para a skill de design `motion-design`; abre um arquivo dela por pergunta |
| escolher o **estilo** do vídeo (oito dialetos vistos em 19 referências, como traduzir para a sua marca) | `references/estilos-de-referencia.md` |
| estilo de vídeo **feito em código** (HUD, partículas, objeto explicado em 3D, colagem de caderno, pixel art; 17 referências com fichas) | `references/estilos-de-referencia-codigo.md` |
| transição entre cenas, coreografia, ritmo de 30 s, checklist de entrega | `references/transicoes-e-coreografia.md` |
| arco de lançamento além de PAS/BAB (projeção de futuro, ciclo de demonstração), estrutura de explainer, vídeo de novidade ou changelog, forma de cena com duração, movimento por batida, verbo de movimento, tipografia em vídeo | `references/catalogo-de-cenas-e-arcos.md` |
| som: briefing, mapa de efeitos, mix, loudness | `acervo-de-midia/references/sonoplastia.md` |
| **canal de destino** (Shorts, Reels, TikTok, LinkedIn, anúncio, LP): chegada, som, primeira tela, zonas, CTA, trilha permitida | `producao-de-video/references/roteiro-por-canal.md` |
| **camadas** da coluna de direção (cenário, câmera virtual, luz, motion, efeito, som): bíblia do vídeo e o que muda por beat | `producao-de-video/references/camadas-de-direcao.md` — na coluna Direção, use os rótulos `Câmera:`, `Luz:`, `Cenário:`, `Efeito:` só quando mudam |
| série, campanha ou persona fora da tabela | aí sim o dossiê completo e as fontes citadas no contexto |

Valores da marca e decisões do responsável: `references/contexto-do-projeto.md`. Não releia o que já leu na sessão.

## Roteiro de venda e VSL

VSL é intenção persuasiva; animação, motion e apresentador são modelos audiovisuais. Para venda, combine `references/narrativa-de-oferta.md` com [VSL, transformação e storyboard](references/vsl-transformacao-e-storyboard.md). VSL com apresentador é produzida pela skill de roteiro de vídeo do canal (se houver); VSL animada usa este contrato audiovisual. Uma tabela de cenas não substitui a construção do argumento nem autoriza geração de mídia.

## Contrato de saída (obrigatório)

**1. Cabeçalho** (uma linha, nada de introdução):
`Tese: … · Persona: … · Framework: … · Duração: … · Formato: … · Universo: … · Premissas: …`

**2. Tabela**, exatamente estas colunas:

| Tempo estimado | Áudio / Narração | Direção de arte / Motion |
| --- | --- | --- |
| 0:00–0:03 | frase de gancho | o que aparece, como entra, como sai |

- **Tempo**: blocos de **3 a 5 s**, contíguos. Só o primeiro pode ter 2–3 s.
- **Áudio**: texto **como será gravado**, sem rótulo ("Narrador:"); **números sempre por extenso**; palavra que sincroniza com a imagem em **negrito**; `[pausa]`, `[música: …]`, `[sfx: …]` entre colchetes. Vídeo sem narração: a coluna leva só colchetes e o texto na tela vai na direção.
- **Direção**: elemento → posição/escala → verbo de movimento → easing/duração → saída/transição. Texto que aparece na tela entre aspas.
- As 3 colunas são uma projeção do contrato único `producao-de-video/references/tabela-de-cenas.md`. Mantenha-as (o validador exige); para storyboard ou produção, expanda por lá.

**3. Ficha**: duração e palavras · beats (clímax e respiros) · **trilha nova com 3 candidatos** (título, autor, duração, licença, crédito, link; **BPM: verificar ao ouvir**) e SFX · **checagem** (SUCCESs n/6, princípios STEPPS, limite honesto) · **falta antes de produzir** (dados, assets, destino do CTA, locução) · decisões visuais tomadas (arquétipo de movimento, camadas, fonte de contraste, caixa, flips contados). · **posicionamento**: a ideia sobre a marca (ou sobre a pessoa, no universo pessoal) que este vídeo reforça, em uma linha.

## Escolha de formatos de vídeo

Antes de desenvolver o roteiro, consultar o [catálogo de 39 formatos](../ganchos-de-video/references/formatos-de-video.md): distinguir narrativa, captação, edição e relação com o público. Selecionar um principal e até dois apoios pela pergunta, evidência e recursos; registrar motivo na ficha. Para prioridades por assinatura e playbooks aprofundados, abrir [aplicação ao projeto](../ganchos-de-video/references/formatos-posicionamento.md). Preservar o contrato de saída desta skill e o modo guia/texto fechado. Formato não comprova resultado nem autoriza inventar experiência, tela ou depoimento.

## Fluxo

1. **Briefing** — ideia, objetivo, **uma persona**, duração, formato, universo. Falta algo → assuma e declare em "Premissas"; no máximo uma pergunta, só se mudar o roteiro inteiro.
2. **Tese em uma frase** — "X parece Y, mas é Z". **Confira o conceito na fonte**: se o pedido traz um conceito trocado, corrija e diga na ficha.
3. **Gancho** (0–3 s) — fórmula de `gancho-e-retencao.md`; quebra o padrão **e** abre a pergunta que o final responde. Varie a fórmula em relação aos últimos vídeos (`buscar_audio.py historico`).
4. **Framework** — um por vídeo (`frameworks-de-roteiro.md`). Sem escolha clara, o arco padrão é o da tabela de duração abaixo.
5. **Áudio primeiro, direção depois** — a imagem **complementa** o áudio, nunca ilustra palavra por palavra. Na direção, **use a spec visual de vídeo do projeto** (cores com papel, componentes, composição, a partir do `marca.json`) e cite o componente pelo nome ("pill", "cartão de slide", "anel tracejado"); o que ela não decide vem da `hyperframes` (`references/look.md`).
6. **Design de movimento** — escolha **um arquétipo** para o vídeo e uma **emoção-alvo por beat**; escreva cada célula na ordem *[emoção] herói → verbo e propriedade → easing e duração → reação secundária → saída* (`references/design-de-movimento.md`, que traduz a skill `motion-design` de interface para vídeo).
7. **Hierarquia** — 1–2 beats-clímax (transição grande, som de impacto); os demais mais quietos; um respiro antes do clímax.
8. **Checar** — SUCCESs ≥ 4/6, 2–3 STEPPS, limite honesto ("não adianta X se falta Y"), e as regras 3 e 9 abaixo (o validador não as vê).
9. **Validar** — `python3 scripts/validar_roteiro.py roteiro.md` (aceita a resposta inteira); corrija os erros e leia os avisos.

## Regras que não se negociam

1. **Gancho ≠ saudação nem "você sabia que…".** É a coisa mais específica e verdadeira que se diz em 3 s.
2. **Cada frase troca o estado visual** por **composição** (fundo, escala, posição, forma, corte), não por mais elementos.
3. **No máximo 2 elementos animando ao mesmo tempo**; o resto em stagger. Bloco com 4+ coisas se mexendo = dividir.
4. **Texto na tela ≤ 6 palavras por vez.** A narração fala, o texto crava.
5. **~2,5 palavras/s** (faixa 2,2–2,8); bloco de 4 s ≈ 10 palavras; teto 14. Respiro marcado com `[pausa]` pode ter menos.
6. **Linguagem falada**: verbo, frase curta, zero jargão de brochura.
7. **Easing sempre**; nada de movimento sem motivo.
8. **Poucos graus de liberdade**: cor sólida, traço limpo, espaço negativo, **uma fonte principal + no máximo uma de contraste** (só na palavra-chave ou no clímax). Caixa, emoji e cor extra: o que fizer sentido no contexto.
9. **Segurança e leitura**: texto na zona segura; **cada troca preto↔branco é um clarão, nos dois sentidos** — nunca mais de 3 por segundo.
10. **Dado real, ou exemplo rotulado.** Número factual tem fonte ou vira `[a confirmar: ___]`. Para explicar um conceito, vale **número hipotético**, com "exemplo ilustrativo" na tela e a conta aberta na ficha. Nunca invente estatística de mercado. Dados do negócio: leia na fonte, que o responsável mantém.
11. **Um vídeo, uma persona**; promessa só do que existe.
12. **Fim com ação ou com a frase que reabre o gancho.** Sem "obrigado por assistir".

## Duração → estrutura (arco padrão)

| Duração | Beats | Palavras | Arco padrão |
| --- | --- | --- | --- |
| 6–10 s | 2–3 | 12–20 | bumper: gancho → produto → CTA (anúncio curto, abertura) |
| 15 s | 4 | 30–38 | gancho → virada → CTA |
| 30 s | 7–8 | 65–75 | gancho → problema → virada → prova → CTA |
| 45 s | 10–11 | 95–110 | pergunta → contexto em pulsos → resposta → CTA |
| 60 s | 13–15 | 125–150 | idem, com 1 respiro no meio |
| 90 s+ | 20+ | 190–225 | capítulos de ~30 s, cada um com mini-gancho |

## Ao fechar o vídeo

Registre trilha, fórmula de gancho e tese: `buscar_audio.py usar --arquivo … --projeto … --gancho … --tese …` (em `acervo-de-midia/scripts/`). É o que alimenta o rodízio de trilha e a variação de gancho.

## Direção e revisão criativa por modalidade

Especifique por camada trajetória, duração, escala, rotação, oclusão e estado inicial/final. Distinga animação do asset e movimento da câmera. O roteiro descreve intenção; o aceite exige quadros representativos e reprodução do render.

Quando a tarefa exigir direção, continuidade ou avaliação criativa, consulte o documento de habilidades criativas do seu projeto, se existir. Para câmera, luz e gesto, use respectivamente as skills `fotografia`, `iluminacao` e `acao` (externas, se instaladas), apenas quando necessárias.

## Design compartilhado também em vídeo

Aplicar [design visual em vídeo](../componentes-visuais-layout/references/design-em-video.md) e seus presets onde couber: cores, fonte, geometria, centralização vertical dos textos nos cards, emojis condicionais, grafismos, backgrounds e efeitos. Vídeo acrescenta direção temporal própria: emoção por beat, trajetória, easing, entrada/permanência/saída, continuidade, câmera, luz, áudio e sincronização. Não reduzir vídeo a slides animados nem substituir os verificadores e referências de movimento existentes por regras estáticas. Recompor cada posição; provar legibilidade nos estados e movimento/som por reprodução do MP4.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| avaliar enquadramento, continuidade e especificação de movimento de uma referência | [`references/catalogo-prompts.md`](references/catalogo-prompts.md) |
| gancho, retenção, o que a pesquisa mostra | `references/gancho-e-retencao.md` |
| palavras, duração, leitura, zona segura | `references/ritmo-e-tempo.md` |
| verbos, transições, tipografia, fonte de contraste, referências de comercial minimalista e b-roll de produto, fotossensibilidade | `references/direcao-de-arte-minimalista.md` |
| estrutura (HRR, PAS, AIDA, BAB, coluna narrativa de 8 frases, cliente herói e marca guia, mito→realidade…) e checagem SUCCESs/STEPPS | `references/frameworks-de-roteiro.md` |
| vídeo de venda: consciência, sofisticação, equação de valor, gancho-história-oferta, stack, isca, jab × right hook | `references/narrativa-de-oferta.md` |
| arcos de anúncio decupados (isca de conceito, parábola de oferta): beats, proporção, direção, portões, adaptação | `references/arcos-de-anuncio-decupados.md` |
| trilha, efeitos, bibliotecas livres, licenças, rodízio, BPM, mixagem | `references/trilha-e-audio.md` |
| exemplo completo e antipadrão | `references/exemplos-de-roteiro.md` |
| fontes dos números usados | `references/fontes-e-referencias.md` |
| marca: narrativa, personas, temas, inventário de comunicação, valores visuais, decisões | `references/contexto-do-projeto.md` (índice) |
| **design de vídeo da marca**: tokens, componentes, regras de quadro, do's e don'ts | `marca.json` e a spec visual de vídeo do projeto (o `frame.md` que a HyperFrames lê: copie para a raiz do projeto de vídeo) |

## Guard-rails

Escrever é livre; **publicar em nome da marca** exige revisão humana. Referência de estilo é linguagem de movimento, não cópia: nada de logo, asset ou trilha de terceiros. Download de áudio só com aprovação.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Produzir o vídeo inteiro a partir do roteiro, com render e autoverificação | `producao-de-video` (comando `/video`) |
| Renderizar o roteiro aprovado | `hyperframes` (tipo em `references/types/`: curto sem voz ou explainer narrado) |
| Cor, fonte, tom, universos | `identidade-de-marca` |
| Princípios de movimento: emoção → movimento, arquétipo, coreografia, princípios clássicos de animação adaptados | `motion-design` (externa, opcional) — via `references/design-de-movimento.md`; o número vem da proporção, não dos milissegundos de interface |
| Design de vídeo: composição de quadro, profundidade, paleta e tipografia aplicadas | `hyperframes` (`references/look.md` lê o `frame.md` da marca; `references/motion.md` para movimento) · `figma` (tokens e quadros do Figma) · `better-typography` · `better-colors` · `better-layout` quando o plugin `interfaces` estiver ativo — **a marca vence sempre** |
| O número do gancho | `dados-e-metricas` |
| CTA, headline, oferta | `copywriting` · montar a oferta: `offers` · lente de cada autor de oferta: `marketing-council` |
| Versão estática | `infograficos` · `carrossel` |
| Trilha e efeito (busca, download, rodízio) | `acervo-de-midia` (`buscar_audio.py`, `sfx_sintetizados.py`, `checar_audio.py`; método em `sonoplastia.md`) |
| Resolver os assets da ficha "falta antes de produzir" (foto, ícone, imagem, b-roll) | `acervo-de-midia` — devolve tabela beat → arquivo → licença |
| Legenda e mixagem | `embedded-captions` · `media-use` (`references/mixing.md`) |
| Revisão antes de publicar | agente `revisor-editorial` |

## Efeitos de edição e direção elaborada

Para escolher efeitos por função narrativa, consultar o [catálogo de 17 efeitos](../producao-de-video/references/catalogo-efeitos-editoriais.md): classificação por assinatura, requisitos, receitas e prova de execução. Não tratar referência nominal como componente pronto. Para campanha, manifesto ou filme conceitual com direção detalhada, aplicar [direção de filmes elaborados](../producao-de-video/references/direcao-filmes-elaborados.md), com decupagem, continuidade, câmera, luz, som e piloto. Preservar os formatos de roteiro e portões desta skill; técnica generativa não é requisito automático.

O repertório de efeitos e o método de filmes elaborados entram sem promover alegações a capacidades validadas. Os arcos de anúncio decupados (isca de conceito e parábola de oferta) são referência própria, ligada à narrativa de oferta.

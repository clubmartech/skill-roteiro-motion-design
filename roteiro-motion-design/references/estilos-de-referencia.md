# Estilos de referência — oito dialetos extraídos de 19 vídeos

Abra ao escolher **o jeito** de um vídeo antes de escrever a direção de arte. **Vídeos feitos em código** (Remotion, Three.js, GLSL: showreel com HUD, infraestrutura em partículas, explicador de objeto único, colagem de caderno, pixel art) estão nos dialetos 9 a 15 de [estilos-de-referencia-codigo.md](estilos-de-referencia-codigo.md). Cada dialeto é uma família de estilo observada em vídeos de referência; a linha "Para a sua marca" diz como traduzir para a identidade do projeto (cores e fontes do `marca.json`, voz de `marca.tom_de_voz`) sem copiar nada. **Regra:** a identidade da marca (`marca.json` e as regras visuais do projeto) é sagrada; o dialeto muda composição, ritmo e estrutura, nunca cor de marca nem fonte.

## Como foi lido (e o que NÃO foi visto)

Análise de 19 vídeos, feita com `producao-de-video/scripts/analisar_referencia.py`: título, canal, duração, descrição pública e um **mosaico de 1 quadro por segundo** (~160 px cada). **Não vi:** áudio e música, a fala (a legenda pública veio vazia), resolução real, nem o movimento entre quadros — transições e ritmo foram **inferidos** da sequência. Serve para paleta, composição, tipografia, estrutura de atos e cadência de cenas; não serve para som nem sincronia fina. O que está em "aprendi" é leitura de imagem, não fato medido. São obras de terceiros: **estilo (ideias), nunca peça, logo, imagem ou trecho.**

## Os oito dialetos

### 1. Filme de produto por prompt (`prompt-ui`)
**Vistos em:** três filmes de produto de empresas de software e IA (56–78 s).
- **Visual:** fundo claro quase vazio (creme, bege, branco), texto pequeno e centrado, **interface recriada em cartões planos** com sombra suave e muita margem. Cada marca muda só o tempero: serifa e faísca terracota (Anthropic); neutro puro com **uma palavra colorida** por frase (OpenAI); gradientes quentes pêssego/lilás e telas de apps em estéticas diferentes (Base44).
- **Dispositivo central:** uma **barra de prompt** com texto sendo digitado e um **cursor** que clica; a tela responde. Lista de passos com marcas de feito, balões, painel de artefatos.
- **Ritmo:** lento, uma ideia por tela, texto que se escreve palavra a palavra, vários segundos de respiro; fecha em **cartão simples com logo e uma frase** que segura longo.
- **Para a sua marca:** adapte o fundo claro ao `cores.fundo` (ou inverta para escuro com a cor primária de destaque). Serve para mostrar **o método** (ferramentas ligando-se, um prompt virando resultado) e o produto sem exagero. Cuidado: recriar interface exige o asset real (regra: texto dentro de tela recriada precisa existir no produto).

### 2. Manifesto em imagem real com cartelas de texto (`manifesto-real`)
**Visto em:** um manifesto de empresa de software (45 s).
- **Visual:** montagem de **pessoas reais fazendo** (cozinha, escritório, rua), planos rápidos de mão, luz natural, intercalada com **blocos de tipografia grotesca enorme** em fundo off-white ("Builders", "It's a mindset"), grade de rostos tipo polaroid, telas de produto dentro de dispositivos; **bumper em cor chapada** com logo branco no início/fim.
- **Ritmo:** corte curto, uma frase de manifesto por cartela, fecha em cor da marca.
- **Para a sua marca:** cartelas na fonte de título pesada sobre fundo escuro; bumper na cor primária chapada. **Rostos de clientes ou alunos só com autorização escrita**; gerar gente por IA para fazer papel de cliente é proibido.

### 3. Apresentador + tipografia grande + UI flutuando (`apresentador-colagem`)
**Visto em:** um vídeo de apresentadora de empresa de software (58 s).
- **Visual:** apresentadora em plano médio, cortes para **linhas de texto enormes que entram escalonadas** com um retrato pequeno encaixado entre as linhas; **telas de app e fotos como recortes soltos** sobre bege, com sombras, adesivos e **marcas de registro** nos cantos; logos de integração que "pipocam"; mascote laranja como acento; bumper em azul-royal chapado no início e no fim.
- **Para a sua marca:** é o dialeto mais próximo de um vídeo de apresentador comum (webcam + legenda + cartões). Ganhos a copiar: **texto grande que entra em linhas com o retrato do orador entre elas**, marcas de registro finas nos cantos, recortes soltos em vez de painéis alinhados.

### 4. Luz cósmica de fonte única (`luz-cosmica`)
**Vistos em:** três peças autorais de luz e partículas (38–56 s) e um filme ilustrado de manifesto de estúdio (1:38).
- **Visual:** fundo preto/azul-marinho; **um elemento luminoso por vez** (ponto, anel, esfera, "sol") cercado por **rastros de luz em órbita desenhados como traço** (curvas que se desenham e se fecham), duotom em degradê (rosa-violeta, pêssego-verde-água), grão discreto. Nos filmes ilustrados (Minima) a luz laranja-branca sobre azul profundo guia a história inteira, com silhuetas e mãos pintadas.
- **Estrutura recorrente:** **começa num pontinho** e cresce (do micro ao macro), uma forma **vira a próxima** (anel → hélice → galáxia), clímax claro e saturado, e **o título só aparece no fim**, pequeno e centrado, sobre branco ou preto.
- **Para a sua marca:** funciona melhor com paleta de uma cor viva sobre escuro. Ótimo para **abertura/vinheta** e para uma virada de transformação (por exemplo, "de [estado A] para [estado B]": ponto → rede → hub). Cuidado com brilho: o clímax claro conta como troca preto↔branco (≤ 3 por segundo, um clarão por cena).

### 5. Objeto monocromático que se transforma (`objeto-monocromatico`)
**Visto em:** uma peça autoral de 25 s com ~1 milhão de visualizações e, em parte, um estudo de motion de 30 s.
- **Visual:** estúdio cinza-claro quase branco, **um objeto por vez, centrado**, com sombra suave (cubo, disco, xícara, losango, teclado), um **ponto preto** como motivo recorrente, e corte para preto no fim. Segundo a descrição pública, o foco foi **quanto detalhe pôr e quanto simplificar**, não animação vistosa.
- **Estrutura:** **cadeia de formas** (cada objeto nasce do anterior por correspondência de forma/posição).
- **Para a sua marca:** conceito em fundo escuro com objetos brancos e um acento na cor primária; ideal para **explicar uma ideia abstrata em 15–25 s** (silo → conexão → sistema). Restrição é a técnica.

### 6. Tipografia cinética por frase, em cenas (`tipografia-cena`)
**Vistos em:** um vídeo de tipografia cinética sobre uma música pop (26 s, 24 fps, 4 dias de trabalho) e uma peça autoral de 42 s.
- **Visual:** título manuscrito em neon rosa sobre preto-azulado com **feixes de luz** saindo de uma fresta; depois **cada palavra ou verso ganha a sua cena tipográfica**, alternando **fundo escuro, branco e campo de cor cheio** (rosa em degradê), cada uma com tratamento próprio (a palavra "waving" ondula; "KICK IN" chuta uma porta; "POP" estoura). Em "hello seven", cartelas minúsculas sobre preto separam trechos de ilustração chapada em cores saturadas.
- **Para a sua marca:** **uma frase = uma cena** serve direto a Reels narrados. Alternar fundo escuro, claro e a cor primária chapada — **respeitando ≤ 3 trocas claro/escuro por segundo**. O tratamento de cada palavra deve vir do **significado** (ver regra 2 do roteiro: movimento complementa, não ilustra).

### 7. Jornada contínua de câmera, escuro → claro (`jornada-continua`)
**Vistos em:** um filme de estúdio para uma plataforma no-code (1:30) e o filme ilustrado de manifesto do dialeto 4.
- **Visual:** uma **câmera que atravessa o mundo** sem corte aparente (zoom que passa por dentro de uma forma e sai em outra cena). No Webflow: **blueprint escuro** (grade, wireframes de interface se montando) → esferas brilhantes → **degradês pastel lavanda/azul/coral** → planetas → cartão creme com logo pequeno. Progressão **do escuro e técnico ao claro e aberto**, que é a própria mensagem.
- **Para a sua marca:** serve a paletas frias e profundas; adapte a progressão escuro → claro à sua cor primária. Serve para **manifesto/abertura de evento** (60–90 s). Caro de produzir à mão; em HyperFrames, faça com 3–4 cenas ligadas por zoom-through (`hyperframes`, `references/motion.md`; conferência com `npx hyperframes keyframes`) em vez de 12.

### 8. Processo de quem faz motion (`processo-de-estudio`)
**Vistos em:** uma aula de geração de ideias em motion design (9:45) e duas aulas de IA com referência (2:33 e 3:32).
- **O que aparece na tela da aula de ideias:** cartelas "TIP 02 — SKETCH", "TIP 03 — LET IT BREW", "BONUS — DESIGN FIRST, ANIMATE SECOND", "NEVER ANIMATE A BAD DESIGN" e um quadro "mindmap · sketches · image ref · footage · moodboard" (a dica 1 parece tratar de reunir referência; a dica 4 não ficou legível — não afirmo qual é). Estética de cartela: condensada pesada, vermelho e amarelo sobre papel quadriculado, alternando com tela do software.
- **As duas aulas de IA** mostram o mesmo princípio por outro lado: **referência controla resultado** (personagem, figurino, local, luz; vídeo de referência para mover a câmera).
- **Para a sua marca (processo, não estilo):** antes de animar, **reunir referências, esboçar e decidir o design**; "design primeiro, animação depois". Já incorporado na etapa "Dialeto e variantes" de `producao-de-video`.

### 9. Processo montado do vazio ao completo (`processo-montado`) — proposta
**Visto em:** explicadores e "receitas" de prompt de motion de sites de terceiros (técnica descrita, sem copiar prompt).
- Começa na tela vazia; cada peça entra com o seu rótulo ou medida, na ordem do raciocínio, até o sistema completo (um funil de vendas, um pedido de ponta a ponta, uma pilha de ferramentas, um fluxo de dados).
- A câmera acompanha a peça nova; no fim, recua para mostrar o todo. Um ator persistente (cursor, linha) liga as peças.
- **Para a sua marca:** é o "mapa do sistema" em movimento — combina com aula e com explicador de ferramenta.
- **Recuo final aceito:** no fim, a câmera recua para o mapa inteiro, mesmo que no 9:16 os nós de 2º nível fiquem pequenos. O recuo mostra o todo, não é para ser lido palavra a palavra. Condições: cada nó já foi lido grande quando entrou; o recuo dura ≤ 2 s antes do cartão final; o título do mapa e o nó central seguem legíveis a 360 px.
- **No 9:16, mapa com no máximo 2 colunas e pills ≥ 52 px no mundo.** Árvore larga (3–4 ramos lado a lado) obriga a câmera a recuar e o texto cai abaixo de 42 px nativos; em 2 colunas empilhadas (ex.: coluna "Entrada" e coluna "Resultado", ligações entre elas por cima ou pela calha), a montagem e o plano médio ficam com fonte × escala da câmera ≥ 42 px. Conteúdo entre ~15 % e ~75 % da altura, sem terço vazio por mais de 1 s; nada nas zonas vermelhas da folha do celular.

### 10. Fala construída em tipografia (`fala-construida`) — aprovado como exceção
**Visto em:** peças de tipografia sincronizada à fala de sites de terceiros.
- As deixas seguem a **fala** (frase e pausa), não a batida; a frase fica legível antes de virar forma; cada palavra tem papel estrutural (sujeito grande, verbo em movimento).
- Usa uma **imobilidade deliberada de ~0,4 s** antes de cada virada: **exceção aprovada pelo responsável do projeto** à regra "nada para por completo" (`guia-de-prompt-hyperframes.md` §4 regra 1), só neste dialeto. Condições do teste aprovado: a pausa cai em silêncio real da voz, a frase está completa e legível, para a tipografia, a malha e o granulado, e o rosto continua vivo. Pausa sem silêncio na fala não entra (a virada vai direto).

## Padrões que se repetem (≥ 3 vídeos) — o que há de mais forte

| Padrão | Onde | Como usar |
| --- | --- | --- |
| **Cartão final sóbrio:** logo centrado, pequeno, sobre cor chapada (azul, laranja, creme, branco, preto), segurado **1,5–2+ s** | filmes de produto ×5, filme de estúdio, peça autoral | o cartão final da marca já cumpre; segurar mais e simplificar |
| **Texto como protagonista:** linhas curtas, uma ideia por tela, entrada palavra a palavra, **uma palavra colorida** | filmes de produto ×5, tipografia cinética | legenda já faz; usar a palavra na cor primária como "pivô" da frase |
| **Dispositivo de prompt + cursor** | filmes de produto ×5 | mostrar "digitar → o sistema responde" para explicar método |
| **Bumper em cor chapada** no início e no fim | filmes de produto ×3 | cor primária chapada de 0,5–1 s com logo, no gancho e no fim |
| **Atos de escuro e claro** (tom técnico → tom aberto) | filme de estúdio, filme ilustrado, tipografia cinética | usar para dar curva de energia; contar as trocas |
| **Micro → macro** (ponto que vira mundo) | peças autorais ×4, filme ilustrado | abertura de vinheta; começa pequeno, cresce, título por último |
| **Título por último**, pequeno | peças autorais ×5 | em vinheta, revelar o nome da marca depois da ideia |
| **Paleta curta:** 1 fundo + 1 família de acento | todos | já é regra desta skill |
| **Respiro em preto/branco com texto minúsculo** entre trechos | peças autorais ×3 | cartela de 0,4–0,8 s para separar capítulos |

## Duração e cadência vistas

Peças de marca: 45–78 s (filmes de produto), 1:30–1:38 (filmes de estúdio). Peças autorais de motion: 21–56 s. Em quadros por segundo de mosaico, a troca de cena típica fica entre **1,5 e 4 s** nos filmes de produto e **0,5–1,5 s** nas peças de tipografia cinética. Uma vinheta de 30 s está na faixa certa; um filme de produto de 60 s pede 12–18 composições.

## Como escolher

| O vídeo é… | Dialeto |
| --- | --- |
| mostrar o método ou o produto (curso, software, serviço) | 1 `prompt-ui` (+ 3 se tiver um apresentador falando) |
| manifesto de marca, chamada de turma ou de lançamento | 2 `manifesto-real` ou 7 `jornada-continua` |
| apresentador explicando com apoio visual | 3 `apresentador-colagem` |
| abertura/vinheta de aula, evento ou série | 4 `luz-cosmica` |
| explicar um conceito abstrato em até 25 s | 5 `objeto-monocromatico` |
| Reels narrado, frase por frase | 6 `tipografia-cena` |
| compartilhar processo/bastidor | 8 `processo-de-estudio` |

Misturar dois dialetos é normal (um domina, outro tempera). Registre a escolha no plano de edição (`producao-de-video/references/direcao-editorial.md`).

## Modelo pronto: `apresentador-mista`

A forma de `apresentador-colagem` que virou padrão: o apresentador falando, abertura com zoom out no rosto, botões das áreas nas cores dos temas, rosto em tela cheia que encolhe para o cartão, janela de interface, túnel de anéis, B-roll com rosto em círculo, mapa que desbloqueia, doca de diagramas do conteúdo e cartão final escuro. Para roteirizar nesse formato, escreva um beat por cena dessa lista; a produção usa `producao-de-video/modelos/apresentador-mista/`.

## Direção por beat — repertório de técnicas cinematográficas

Use um catálogo online de técnicas cinematográficas como vocabulário de plano, não como novo framework de narrativa nem como catálogo de presets aprovados. Preserve a tese, a prova, o gancho e o contrato de três colunas da skill. Especifique **na coluna visual**: função do beat → estado inicial → uma ação legível → comportamento da câmera ou das camadas → estado final → vínculo com a próxima cena. Associe som ao evento na coluna de áudio só quando ele ajudar a perceber a mudança. Para gravar, gerar um B-roll autorizado ou compor, entregue o detalhamento à tabela de cenas de produção, sem abrir colunas novas no roteiro.

| Escolha editorial | Direção reutilizável | Reprove se… |
| --- | --- | --- |
| **Lousa** — causalidade e regra de decisão | Vista superior e câmera fixa; um traço por relação, com alerta de estado por forma e texto. Referências: vista superior (overhead) e estilo esboço (sketch). Lousa é direção própria; não é um preset do catálogo. | As duas saídas só se distinguem pela cor, ou a mão esconde o resultado. |
| **Neobrutalista** — contraste entre conceitos/estados | Blocos chapados e contornos com hierarquia, contraste tipográfico e um estado dominante por vez. Two Color e Negative Space ajudam a limitar a composição, sem substituir a direção da marca. | As duas chamadas disputam a leitura ou a sombra se torna mais importante que o contraste do conceito. |
| **Colagem** — metáforas, documentos e passagem de contexto | Use Collage e Mixed Media: textura, bordas visíveis e profundidade modesta. Cada recorte precisa explicar, identificar ou provar algo. | Asset de terceiro sem direitos, recorte decorativo ou artefato simulado apresentado como evidência real. |
| **Tech Noir** — ambientação, tensão tecnológica e revelação | Tech Noir + luz motivada: a tela realmente ilumina o metal ou uma região da cena; a cor da marca é pontual onde a identidade pede. Mascote ou personagem da marca segue a finalidade permitida pela identidade, sem entrar em oferta ou anúncio por associação com o estilo. | Só há um filtro de cor da marca, o objeto que explica não se lê, ou o look altera a regra visual da pauta. |

**Piloto sugerido — “Enviar a proposta não é o mesmo que fechar a venda”:** mantenha fala e duração iguais entre Lousa e Neobrutalista. Na Lousa, traço do envio → condição → duas saídas com rótulos distintos. No Neobrutalista, um bloco neutro de entrada → diferença explícita entre os estados. A cena passa quando o quadro final permite distinguir envio de fechamento no celular, com ou sem áudio. Use “Exemplo simulado” e não invente resultado de conta real. Colagem só entra nesse piloto se um recorte autorizado adicionar informação.

**Não mudar as fontes anteriores:** estrutura de roteiro, didática, gancho e variantes permanecem nas referências já adotadas; o repertório cinematográfico resolve **como mostrar**, não **o que afirmar**. Filmes, prévias, prompts e efeitos de terceiros continuam como links de estudo, sem importação automática para o acervo.

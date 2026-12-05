# Exemplos de roteiro

Abra para calibrar o nível de detalhe esperado. O exemplo 1 passa no `validar_roteiro.py` sem aviso — é o piso de qualidade.

## Exemplo 1 — 32 s, vertical 9:16, dialeto tipográfico puro

`Tese: a casa lotou, mas sem etiqueta no cupom você não sabe de onde veio a mesa · Persona: dono de restaurante de bairro · Framework: PAS · Duração: 32 s · Formato: 1080×1920, 30 fps, narração + legenda · Universo: institucional · Premissas: sem número de mercado; CTA genérico até o responsável definir o destino`

| Tempo estimado | Áudio / Narração | Direção de arte / Motion |
| --- | --- | --- |
| 0:00–0:03 | Seu restaurante lotou. **Mas você não sabe por quê.** | Fundo preto, já em movimento no frame 1. "seu restaurante lotou." em branco, 120 px, centro; CRAVA com punch de escala (1,1→1, ease-out 0,2 s). Na palavra "quê", FLIP de cor total para branco e "por quê?" na cor de destaque, 300 px, ocupa o quadro. |
| 0:03–0:07 | A planilha põe tudo em "indicação". A gaveta da análise. | Fundo branco. Barra horizontal preta vazia cruza o quadro; dentro dela o rótulo "indicação" DIGITA letra a letra (0,6 s). Quadrado na cor de destaque CAI do topo e SOME dentro da barra no "gaveta"; a barra PULSA uma vez. |
| 0:07–0:11 | O culpado é cupom sem etiqueta. A mesa chega sem origem. | Corte seco para fundo preto. Um ícone de cupom (traço branco, 1,5 px) centrado; uma seta branca ENTRA da esquerda e para ao tocar o cupom. Sobre o cupom, ponto de interrogação na cor de destaque DESENHA (traço, 0,4 s) na palavra "origem". |
| 0:11–0:15 | Código por canal é essa etiqueta. Cinco campos no canto do cupom. | Fundo branco. "código" em preto, 260 px, MÁSCARA de baixo para cima. Cinco pílulas na cor de destaque ENTRAM em stagger de 60 ms, à direita do cupom, alinhadas em coluna; cada uma com um ponto branco no lugar do texto (rótulos só no próximo bloco). |
| 0:15–0:20 | Canal, data e promoção são os três que não podem faltar. | Mantém fundo e pílulas. Três das cinco ganham os textos "canal", "data", "promoção" (peso 700, branco) em stagger de 120 ms, sincronizados com cada palavra da voz; as duas restantes ESCURECEM para 30% de opacidade. |
| 0:20–0:24 | Padronize o código. Minúscula, sem espaço, sempre igual. [pausa] | **Respiro:** fundo preto, quase nada se move. "minúscula · sem espaço · sempre igual" em branco, 90 px, três linhas, CRAVA linha a linha a cada vírgula. Última linha PULSA suavemente (±3% de escala) durante a pausa. |
| 0:24–0:28 | Aí a planilha finalmente diz: **foi este post.** | **Clímax.** Zoom through pelo "o" de "post" abre íris circular até o fundo branco. Barra de gráfico na cor de destaque CRESCE de 0 a 100% (ease-out, 0,7 s) e o rótulo "canal: post-do-sábado" aparece sobre ela; som de impacto na palavra "post". |
| 0:28–0:32 | Etiquete o próximo cupom antes de entregar. Comece hoje. | Fundo na cor de destaque sólida. "etiquete o próximo cupom." em branco, 110 px, MÁSCARA de baixo para cima; botão-pílula branco com "comece hoje" ENTRA com punch na última palavra. Assinatura discreta da marca na base da zona segura. |

**Ficha**
- **Duração e palavras:** 32 s · 78 palavras (2,4 por segundo) · 8 beats · clímax no bloco 7 · respiro no bloco 6.
- **Trilha:** 3 candidatos novos de `buscar_audio.py buscar "electronic beat"` (título · autor · duração · licença · crédito · link) — aguardando aprovação · BPM: verificar ao ouvir (ideal 120, blocos de 4 s).
- **SFX:** impacto no "post" (bloco 7); 3 batidas curtas nas pílulas (bloco 5); o resto, silêncio.
- **Checagem:** SUCCESs 5/6 (emocional fraco) · STEPPS: valor prático, trigger (a planilha de toda segunda) · limite honesto: "não adianta casa cheia se falta a etiqueta" (pode entrar no bloco 3).
- **Falta antes de produzir:** destino do CTA `[a confirmar]` · locução (voz gravada ou TTS) · ícone de cupom em traço fino.
- **Decisões visuais:** sem fonte de contraste · minúsculas · 5 trocas preto↔branco (dentro do bloco 1, e nas passagens 2→3, 3→4, 5→6 e 6→7), separadas por 3 s ou mais — longe do limite de 3 por segundo.

### Por que funciona

| Escolha | Efeito |
| --- | --- |
| Bloco 1 começa **em movimento** e vira o fundo na palavra "quê" | quebra o padrão e abre a pergunta ("por quê?") que o bloco 7 responde |
| Cada frase do áudio troca de **fundo/escala/posição** | mudança drástica sem encher a tela |
| Bloco 5 usa as **pílulas já presentes** (3 ligam, 2 apagam) | continuidade: o espectador *vê* o que importa sem novo elemento |
| Bloco 6 é **respiro** | cria o contraste que faz o bloco 7 ser sentido como clímax |
| Só **1 transição grande** (zoom through) | a hierarquia mantém o impacto |
| CTA de uma frase | zero narração concorrente com o botão |

## Exemplo 2 — o mesmo bloco 1, antipadrão × padrão

| | Áudio | Direção |
| --- | --- | --- |
| **Fraco** | "Olá! Hoje vamos falar sobre uma coisa muito importante para o seu negócio: o código do cupom." | "Aparece o logo e depois o título com uma animação legal." |
| **Forte** | "Seu restaurante lotou. **Mas você não sabe por quê.**" | "Fundo preto, já em movimento; 'seu restaurante lotou.' CRAVA com punch; na palavra 'quê', flip de cor total e 'por quê?' na cor de destaque ocupa o quadro." |

O fraco: saudação, tema anunciado, imagem que só repete a voz, logo antes do primeiro ponto de interesse. O forte: afirmação específica, pergunta aberta, movimento no frame 1.

## Esqueleto reutilizável (copiar e preencher)

```
**Tese:** …  **Duração:** …  **Formato:** …  **Dialeto:** produto | editorial | tipográfico  **Arco:** …

| Tempo estimado | Áudio / Narração | Direção de arte / Motion |
| --- | --- | --- |
| 0:00–0:03 | [gancho — fórmula: …] | [elemento · posição · verbo · easing · saída] |
| 0:03–0:07 | … | … |
| … | **clímax** | transição grande aqui (só 1–2 no vídeo) |
| 0:28–0:32 | [CTA de uma frase] | [botão/endereço na zona segura] |

**Falta antes de produzir:** dados e fontes · assets · destino do CTA · sound design
```

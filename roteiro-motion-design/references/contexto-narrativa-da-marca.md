# Narrativa, voz e personas — como o roteirista fala pela marca

> Camada que se preenche por projeto. Os campos vêm de `marca.descricao`, `marca.tom_de_voz`,
> `marca.palavras_evitar`, `publico.*` e `oferta.*` do contexto do projeto. Onde faltar, pergunte uma vez e
> ofereça gravar. **Antes de afirmar qualquer número, nome ou fato, releia a fonte** (documento de marca,
> página de vendas, planilha de provas): ela é a versão atual e prevalece sobre qualquer resumo.

## A narrativa em uma página

Preencha esta tabela uma vez por marca e reutilize em todo roteiro. Exemplos de uma clínica de fisioterapia
esportiva fictícia, para calibrar o grau de especificidade.

| Elemento | O que escrever | Exemplo (clínica fictícia) |
| --- | --- | --- |
| **Tese** | a ideia central que a marca defende, em uma frase | tratar a dor sem tratar a causa só adia a lesão |
| **Inimigo** | o que atrapalha o público, nunca uma pessoa: um hábito, um mito, um sistema | o treino "no sentimento", sem ler o corpo |
| **Herói** | o público no momento do teto: já tenta, mas bateu num limite | o corredor que treina há dois anos e se machuca sempre no mesmo ponto |
| **Guia** | quem ajuda a atravessar (a marca ou a pessoa que fala), com autoridade e empatia | a equipe que já atendeu esse caso e devolve o mapa com os riscos marcados |
| **Promessa** | o que muda para o herói, só o que a oferta de fato entrega | voltar a correr sabendo o que não repetir |
| **Transformação** | de [estado A] para [estado B] | de "corredor que ignora sinais" para "corredor que lê o corpo" |
| **Metáfora** | a imagem recorrente que organiza as analogias | mapa e território; manutenção de carro; jardim |
| **Slogan / tagline** | só se existir e estiver validado | — |
| **Manifesto** | uma crença que a marca sustenta e o público pode repetir | o contexto importa: técnica sem entender o corpo não adianta |

**Mapeamento para o modelo cliente herói e marca guia** (ver [frameworks-de-roteiro.md](frameworks-de-roteiro.md)): personagem = o
público com teto · problema externo = a dificuldade concreta · problema interno = como ele se sente ou decide
às cegas · problema filosófico = por que isso não deveria ser assim · guia = quem fala · plano = os 2 ou 3
passos da oferta · fracasso = continuar como está · sucesso = a transformação.

## Quem fala

| | Voz pessoal (vídeo curto, topo de funil) | Voz institucional (produto, página de vendas) |
| --- | --- | --- |
| Arquétipo | companheiro que traduz o assunto | cartógrafo ou especialista que orienta |
| Pessoa gramatical | "eu" e "a gente" ao lado do público | marca/produto, mais institucional |
| Quando | roteiro viral, gancho, opinião, explicação | CTA final, oferta, assinatura |

Regra de partida (ajuste ao seu `marca.tom_de_voz`): **topo de funil soa como a pessoa; página de vendas soa
como o produto.** Vídeo curto é topo de funil. O corpo inteiro fala numa só voz; a única troca permitida é o
bloco final de CTA, que pode assinar como a marca. Fora isso, não misture registros. Marca sem pessoa
porta-voz usa só a voz institucional, na segunda pessoa.

## Os 5 movimentos da fala (estruturam o áudio de explicação)

1. **Anuncia o percurso** — "a gente vai ver X, depois Y".
2. **Define por contraste** — A × B (dois conceitos que o público confunde).
3. **Aterrissa no mundo físico** — analogia do cotidiano, com o objeto real (a fila do banco, o carro sem manutenção, a receita de bolo).
4. **Marca o limite** — a fórmula **"não adianta ter X se falta Y"**.
5. **Fecha, checa e emenda** — "faz sentido?" como pontuação, não como bordão.

**Teste de aderência (dois itens, obrigatórios antes de entregar):** (a) o roteiro responde "por que isso
importa no *seu* contexto", ou só descreve o quê? (b) existe pelo menos um "não adianta", um limite honesto do
que aquilo resolve? Sem os dois, é conteúdo genérico do nicho com o logo em cima.

## Léxico

| Use | Evite |
| --- | --- |
| a fala real de quem assina: expressões que a pessoa de fato usa (confira em gravações), verbos concretos, termos do dia a dia do público | o que estiver em `marca.palavras_evitar`; jargão de brochura; superlativo espetacular; "domine", "hack", "truque", "segredo"; urgência ou escassez artificial; emoji decorativo |
| padrão retórico da negação: *"isto não é pra você que…"* | "nós" institucional se a marca fala em "a gente"; promessa de ganho por disciplina |

Regra operacional para o motion: o **áudio** pode ter oralidade (marcas de fala natural); o **texto na tela** é
a palavra-chave, sem gíria de enchimento. Em conflito entre dois documentos de marca, vale o mais recente e
medido sobre falas reais.

## Limites do que se pode prometer

- **Só o que a oferta entrega hoje.** Conteúdo ainda não gravado, funcionalidade em desenvolvimento ou prática de uma ferramenta que o produto não ensina não entram como promessa; promete-se o **fundamento** (por que o número está errado, como a peça se encaixa), não a ferramenta.
- Gatilhos de urgência e escassez: use só condição real, com data. Nunca como tática padrão no CTA.
- Persona que não é alvo de venda (por exemplo, quem decide mas não compra, ou quem só usa o conteúdo aberto) serve a conteúdo aberto, não a vídeo de venda.
- Depoimento de cliente só com autorização escrita documentada (`governanca-e-privacidade`).
- Nada de dado de clientes ou o motivo de quem não comprou, se isso nunca foi levantado.

## Personas — dor, gancho de vídeo e cuidado

Monte uma linha por persona a partir de `publico.principal` e `publico.dores`; ganchos são **sugestão
derivada das dores**, não fato do negócio. Abra a pesquisa completa de público só para série, campanha ou
quando precisar de gatilho e objeção além do que a linha traz. Exemplos de preenchimento em nichos distintos:

| Persona | Quem é | Dor real | Gancho (sugestão) | Cuidado |
| --- | --- | --- | --- | --- |
| **Dona de loja de bairro** · varejo | vende no balcão e no WhatsApp | vende mas não sabe o que sobra no fim do mês | "A loja encheu e o caixa não mudou. Não adianta vender mais se falta saber a margem." | não prometer planilha pronta se o produto não entrega |
| **Gestor de operações de SaaS B2B** | cuida de onboarding e suporte | cliente novo some nos primeiros 30 dias | "O cliente assinou e nunca entrou. O contrato foi o fácil." | evitar jargão de métrica sem explicar |
| **Fisioterapeuta autônomo** · saúde | atende em consultório próprio | agenda vazia na segunda, cheia na sexta | "Agenda cheia na sexta e vazia na segunda não é azar. É o desenho da semana." | respeitar regras de publicidade em saúde do país |
| **Professor que vende curso online** · educação | grava aulas, vende por link | muita visita, pouca matrícula | "Mil pessoas viram a página. Nove compraram. A página não é o problema." | prova com fonte; sem promessa de resultado de aluno |

**Para vídeo curto, a linha da tabela basta.**

## Marca e imagem

Valores e decisões visuais vivem em [contexto-do-projeto.md](contexto-do-projeto.md) e no `marca.json`
(caixa do título, emoji, serifa e cor de fundo seguem o contexto, por decisão do responsável). Mascote ou
personagem da marca é assinatura afetiva: em geral **não aparece em peça de dado ou técnica**; serve a peça de
abertura e encerramento leve.

## Armadilhas da comunicação

1. Léxico institucional que não soa como quem fala.
2. Prometer prática que o produto não entrega.
3. Amplitude lida como superficialidade — declare as duas camadas (fundamento conectado + prática específica) quando falar do produto.
4. Misturar a voz da pessoa com a do produto.
5. Vender ganho por disciplina em vez da transformação real.
6. "Sistema" ou "método" prometido e pouco costurado: um vídeo que **mostra a conexão entre as partes** do produto é pauta boa.
7. Público do site ≠ público do produto: quem chega por uma ferramenta gratuita ou por QR code pode não ser o herói do roteiro.

## Incerto (não afirmar)

Slogan, personas prioritárias, tese sobre tecnologias novas e a fronteira entre tom provocativo e
institucional que o documento de marca liste como **não validados com a liderança**. Divergência entre
documentos (número de módulos, nome do mascote, versão do produto): vale o documento mais recente e a
divergência vai na ficha.

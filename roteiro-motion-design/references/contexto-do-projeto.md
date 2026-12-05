# Contexto do projeto — índice (roteiro de motion design)

> Camada que liga esta skill ao seu negócio. O `SKILL.md` descreve o método de forma agnóstica; tudo que
> depende de marca, público, oferta, mercado e canais vem do arquivo de contexto do projeto
> (`CONTEXTO-DO-PROJETO.md` na raiz, ou o caminho em `CONTEXTO_PROJETO`) e do `marca.json`
> (`MARCA_CONFIG`, ou `marca.config_visual`). Sem eles, a skill pergunta só o que falta e usa a paleta
> neutra, com aviso.

## Campos que esta skill usa

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | Assinatura, CTA final e ficha | Empresa Exemplo | Não: "a marca" |
| `marca.descricao` | Base da tese e da promessa | clínica de fisioterapia esportiva para corredores amadores | Sim para roteiro de marca |
| `marca.tom_de_voz` | Voz do áudio e léxico | direto, próximo, sem jargão | Não: perguntar uma vez |
| `marca.palavras_evitar` | Termos e promessas proibidos no áudio e na tela | "garantido", "milagre", "segredo" | Não |
| `marca.config_visual` | Caminho do `marca.json` (cores, fontes, logo) | `marca.json` | Não: paleta neutra e aviso |
| `marca.universos` | Quais "vozes" existem: institucional (empresa) e pessoal (quem assina) | institucional; pessoal da fundadora | Não: universo único |
| `mercado.idioma` | Idioma, variante e ritmo da narração | pt-PT, es-MX, en-US | Sim (padrão: idioma do pedido) |
| `mercado.paises` | Referências culturais, formatos de data e moeda na tela | Portugal; México | Não |
| `mercado.moeda` | Preço e números por extenso na tela | EUR, MXN | Só em roteiro de oferta |
| `mercado.segmento` | Exemplos, analogias e vocabulário | saúde, SaaS B2B, varejo | Não |
| `mercado.jurisdicao_privacidade` | Regras sobre dados e imagem de pessoas | GDPR, LGPD, CCPA/CPRA | Quando houver pessoa ou dado de cliente |
| `publico.principal` | A persona do vídeo | corredor amador que já teve lesão | Sim |
| `publico.dores` | Gancho e problema do roteiro | 3 a 5 dores | Não: pergunte ou derive |
| `publico.nivel` | Quanto contexto antes do conceito | iniciante | Não |
| `oferta.produtos` | O que o vídeo promete e vende | plano mensal de avaliação | Em vídeo promocional |
| `oferta.preco_e_modelo` | Oferta, condição e garantia | assinatura mensal | Em vídeo promocional |
| `oferta.provas` | Números e casos citáveis, cada um com fonte | "1.200 atendimentos em 2025 (relatório interno)" | Não: sem prova, exemplo rotulado |
| `canais.ativos` | Destino, proporção e CTA | Reels, YouTube, LinkedIn | Sim para fechar formato |
| `operacao.repositorio_ativos` | Pasta de mídia, áudio e logos (`ATIVOS_DIR`) | `ativos/` | Não |
| `operacao.aprovacao` | Quem aprova antes de publicar | responsável pelo canal | Sim, antes de publicar |
| `operacao.regras_do_projeto` | Regras de publicação, direito de imagem e promessa | arquivo de guardrails | Não |

Campo faltante e necessário à tarefa: pergunte só ele e ofereça gravar no arquivo. Nunca invente valores.

## Quais arquivos abrir (nesta ordem, conforme o pedido)

| Se o roteiro precisa de… | Abra |
| --- | --- |
| **narrativa, tese, inimigo, voz, léxico, personas, o que não prometer** — sempre, antes de escrever | [`contexto-narrativa-da-marca.md`](contexto-narrativa-da-marca.md) |
| **o assunto**: tese, conceitos, mitos → realidade e ideias de vídeo do seu conteúdo | [`contexto-banco-de-temas.md`](contexto-banco-de-temas.md) |
| **o que a marca já publicou**, o que existe de vídeo/áudio/animação, personagens e decisões pendentes | [`contexto-acervo-de-comunicacao.md`](contexto-acervo-de-comunicacao.md) |
| valores visuais, formatos e encadeamento com produção | este arquivo |

Fluxo de leitura típico: persona (narrativa) → tema (banco de temas) → framework (`frameworks-de-roteiro.md`) →
escrever → conferir decisões pendentes (acervo).

## Qual universo

O universo vai no campo "Universo" do cabeçalho do roteiro (ver `SKILL.md`): **institucional** (a empresa,
autoridade, estética gráfica) ou **pessoal** (uma pessoa, primeira pessoa, opinião, editorial). Defina o
padrão em `marca.universos`; sem ele, pergunte uma vez. Em geral o topo de funil soa como a pessoa que
fala; a página de vendas soa como o produto. Roteiro com rosto ou opinião pessoal é outro universo, e a
estética editorial substitui a geométrica.

## Valores visuais da marca (não derivar, não aproximar)

Os valores vêm do `marca.json`; esta tabela mostra de onde cada papel sai. Sem `marca.json`, use a paleta
neutra: primária `#2563EB`, secundária `#0F172A`, destaque `#F59E0B`, fundo `#FFFFFF`, texto `#111827`, fonte
Inter, e avise.

| Papel no vídeo | Origem |
| --- | --- |
| Cor de destaque do vídeo (a palavra-chave) | `cores.primaria` (ou `cores.destaque`, se a primária for escura demais para o fundo) |
| Fundos que alternam o ritmo | `cores.fundo` e `cores.secundaria`/`cores.texto`; se o par não for preto e branco, a conta de flips vale igual |
| Gradiente de encerramento | derivado de `cores.primaria` (claro e escuro dela), só em CTA/encerramento |
| Acentos extras (um por peça, nunca protagonista) | `cores.destaque` |
| Fonte | `fontes.titulo` e `fontes.texto`; uma principal + no máximo uma de contraste |
| Logo | `logo.claro` / `logo.escuro`, só o arquivo oficial do kit de marca |
| Mascote ou personagem (se houver) | assinatura afetiva; em geral não protagoniza peça de dado ou técnica |

Mapeamento para o minimalismo: **flip de cor total = alternar o fundo claro e o escuro**; a **cor de destaque**
cai numa palavra-chave dentro da frase. **Fonte de contraste** (serifa, mono, condensada) permitida para
destaque, com as regras de [`direcao-de-arte-minimalista.md`](direcao-de-arte-minimalista.md). Se a identidade
da marca tem decisões próprias (caixa do título, emoji, serifa, fundo colorido), registre-as no
`CONTEXTO-DO-PROJETO.md` como ponto de partida, não teto, e declare a escolha na ficha.

## Voz do áudio

A voz vem de `marca.tom_de_voz`. Base que funciona para quase todo caso: segunda pessoa informal, frases
curtas, afirmação ou pergunta em vez de rótulo, **limite honesto** ("não adianta ter X se falta Y"), analogia
do cotidiano, a negação como recurso ("isto não é para quem quer…"). Evite superlativo, urgência artificial e o
que estiver em `marca.palavras_evitar`. Detalhe: [`contexto-narrativa-da-marca.md`](contexto-narrativa-da-marca.md).
O texto passa por revisão humana antes de publicar (agente de revisão editorial do projeto, se houver).

## Formatos e destino

| Destino | Formato | Observação |
| --- | --- | --- |
| Reels / Shorts / TikTok | 1080×1920, 30 fps | zona segura em `ritmo-e-tempo.md`; vídeo curto costuma ficar até ~30 s |
| YouTube / aula / site | 1920×1080 | capa e miniatura são peça à parte |
| Feed LinkedIn/Instagram | 1080×1080 ou 1080×1350 (imagem) | imagem estática é `infograficos` ou `carrossel`, não vídeo |

Os destinos reais vêm de `canais.ativos`.

## Encadeamento com a produção

1. Roteiro aprovado → `hyperframes` (entrada obrigatória para vídeo; roteia sozinho).
2. Peça curta, sem narração, tipografia cinética (< ~10 s, até ~30 s) → `hyperframes` (`references/film.md` § peças curtas de motion; `kinetic-typography` para o texto).
3. Narrado, multi-cena, explainer → `hyperframes` (`references/types/explainer.md`); narração a 2,5 palavras/s.
4. Legenda queimada → `embedded-captions`; mix → `media-use` (`references/mixing.md`); voz e trilha → `media-use`; foto/ícone/áudio do acervo → `acervo-de-midia`.
5. Valores da marca entram no briefing do `hyperframes` como design spec (cores, fonte, voz) — **não deixe a suíte escolher paleta**.
6. Áudio: **faixa nova a cada vídeo**, de biblioteca livre, com licença arquivada e uso registrado — protocolo e bibliotecas em [`trilha-e-audio.md`](trilha-e-audio.md). Se a marca não tem locução, SFX nem vinheta própria, preveja isso no roteiro. Faixa sem licença arquivada não entra em vídeo publicado.

O roteiro entrega **a tabela + ficha "falta antes de produzir"** (dados e fontes, assets, destino do CTA, sound design, decisões visuais pendentes); quem produz recebe exatamente isso.

## Dados e fontes no roteiro

Todo número é real e citado, ou vira `[a confirmar: ___]` — mesma regra dos infográficos. Dados do negócio
(`oferta.*`, provas, preços) vêm do arquivo de contexto ou da fonte que o responsável mantém; **leia sempre na
fonte, no momento do uso**: resumos copiados envelhecem, e em divergência a fonte vence. Campo que a própria
fonte marca como a confirmar vira placeholder no roteiro. **Duas fontes divergem** (por exemplo, a página de
vendas e o documento do produto) → vale a de data de revisão mais recente, e a divergência vai na ficha para o
responsável corrigir. **Destino do CTA**: se o link ou o estado do checkout não está documentado,
`[a confirmar: destino do CTA]`. Número de mercado citado numa aula ou entrevista leva "segundo a aula" ou a
fonte original. Métricas: `dados-e-metricas`.

## Vídeo promocional — o filtro da marca sobre os métodos de oferta

Vídeos promocionais usam métodos de oferta (consciência de mercado, equação de valor, crenças falsas, documentação) no desenho da narrativa
([`narrativa-de-oferta.md`](narrativa-de-oferta.md)). Importe a arquitetura e filtre o sotaque pelo tom da
marca:

| Entra (arquitetura) | Fica de fora (sotaque), salvo se a marca for assim |
| --- | --- |
| estágio de consciência, mecanismo, equação de valor, gancho-história-oferta, stack, garantia, regras da isca, jab × right hook, "documente, não produza" | gritaria, caixa alta, "segredo", superlativo, número de faturamento, urgência artificial, visual de guru digital |

- **A voz continua a da marca:** o gancho de erro ("o que você está fazendo errado") vira limite honesto e negação.
- **Oferta, preço, garantia e condições** vêm de `oferta.*` ou do documento do produto, lido no momento do uso; prazo de garantia e fim de condição que a fonte marca como a confirmar seguem a confirmar. Oferta anunciada vincula: confira a lei de consumo do mercado (`mercado.paises`).
- **Escassez:** só a condição real, com data, nunca contador inventado.
- **Prova:** depoimento de cliente só com autorização escrita; rosto gerado por IA nunca faz papel de cliente.
- **Documente, não produza:** o bastidor real (gravação de tela, atendimento, rascunho) é o material preferido para público frio.
- **Referência visual comum:** quadro manuscrito com marca-texto em cor de acento, regras numeradas e seta para a oferta. Cabe como marca-texto, nunca como fundo.

## Guard-rails

As regras do seu projeto (`operacao.regras_do_projeto`, se houver) vencem esta skill. Escrever roteiro é livre;
**publicar em nome da marca** pede confirmação (`operacao.aprovacao`). Depoimento de cliente só com
autorização escrita (`governanca-e-privacidade`). Não usar asset, logo ou trilha de terceiros — as
referências (Apple, Vox etc.) são de linguagem de movimento.

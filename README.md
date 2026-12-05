# roteiro-motion-design

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Vídeo**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Escrever roteiros de animação e motion design minimalista de alto impacto (referência Apple, Vox, tipografia cinética) em tabela de 3 colunas — tempo em blocos de 3 a 5 s, áudio/narração e direção de arte/motion —, com gancho nos 3 primeiros segundos, ritmo áudio×visual sincronizado e retenção.

**Quando usar.** Use para "roteiro de animação", "roteiro motion", "roteiro de vídeo animado", "roteiro de reels/shorts", "storyboard", "vídeo animado", "tipografia cinética", "explainer", "vídeo promocional", "VSL", "transforma essa ideia em vídeo".

**Quando não usar.** NÃO use para renderizar o vídeo (`hyperframes`), roteiro com apresentador (skill de roteiro de vídeo do canal) nem texto de post (`redacao-editorial`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na raiz do projeto, onde estão o CONTEXTO-DO-PROJETO.md e o marca.json (cores e fontes entram na coluna de direção).
2. Peça o roteiro com tema, duração, canal (Reels, Shorts, anúncio) e se há narração; para vídeo de venda, diga a oferta e o público.
3. Confira a tabela de 3 colunas: gancho nos 3 primeiros segundos, um verbo de movimento por elemento e a ficha de trilha com 3 candidatos.
4. Rode o validador antes de entregar para produção e só então passe o roteiro aprovado à skill que renderiza o vídeo.

## Exemplo

**Pedido ao agente:**

> Roteiro de 30 segundos em vertical para uma clínica veterinária de Lisboa explicar por que a vacina anual não pode ser adiada, sem narração, só tipografia cinética.

**O que você recebe:**

Tabela com 7 blocos de 3 a 5 s: gancho de pergunta (0–3 s) com palavra-chave cravada, três beats de consequência com número e fonte [a confirmar], virada de 'antes e depois', CTA único com o contacto da clínica. Ficha com 3 candidatos de trilha livre (licença e crédito), lista curta de efeitos sonoros e checagem de contraste e de piscadas por segundo.

**Script da skill, para conferir instalação e opções** — rode dentro da pasta da skill (`roteiro-motion-design/` neste repositório ou `~/.claude/skills/roteiro-motion-design/` depois de instalar):

```bash
python3 scripts/validar_roteiro.py --help
```

## O que vem no repositório

```
SKILL.md
references/
  arcos-de-anuncio-decupados.md
  catalogo-de-cenas-e-arcos.md
  catalogo-prompts.md
  contexto-acervo-de-comunicacao.md
  contexto-banco-de-temas.md
  contexto-do-projeto.md
  contexto-narrativa-da-marca.md
  design-de-movimento.md
  direcao-de-arte-minimalista.md
  estilos-de-referencia-codigo.md
  estilos-de-referencia.md
  exemplos-de-roteiro.md
  fontes-e-referencias.md
  frameworks-de-roteiro.md
  gancho-e-retencao.md
  historia-real-animada.md
  interface.md
  narrativa-de-oferta.md
  ritmo-e-tempo.md
  transicoes-e-coreografia.md
  trilha-e-audio.md
  vsl-transformacao-e-storyboard.md
scripts/
  validar_roteiro.py
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.descricao` | uma frase sobre o que a empresa faz e para quem |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `marca.universos (novo)` | ver `references/contexto-do-projeto.md` da skill |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `publico.dores` | 3 a 5 dores |
| `publico.nivel` | iniciante, intermediário, avançado |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `oferta.provas` | números e casos que podem ser citados, cada um com fonte |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `ATIVOS_DIR` | não | não | Pasta de ativos (imagens, vídeos, sons, logos). | padrão $PROJETO_RAIZ/ativos; trilha em $ATIVOS_DIR/audio/ Ex.: `ativos/`. |
| `CONTEXTO_PROJETO` | não | não | Caminho do arquivo de contexto do projeto. | padrão $PROJETO_RAIZ/CONTEXTO-DO-PROJETO.md |
| `MARCA_CONFIG` | não | não | Caminho do `marca.json` (paleta, fontes, logo). | padrão $PROJETO_RAIZ/marca.json; sem ele, paleta neutra e aviso |

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

**Python 3.10+** — os scripts usam só a biblioteca padrão.

## Instalação

```bash
gh repo clone clubmartech/skill-roteiro-motion-design
cd skill-roteiro-motion-design
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `roteiro-motion-design` (no Claude Code, `/skills` lista as instaladas).
3. Rode um script com `--help` para conferir dependências e variáveis antes do uso real.

## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-de-midia`](https://github.com/clubmartech/skill-acervo-de-midia)
- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`carrossel`](https://github.com/clubmartech/skill-carrossel)
- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`estilos-de-copywriting`](https://github.com/clubmartech/skill-estilos-de-copywriting)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`ganchos-de-video`](https://github.com/clubmartech/skill-ganchos-de-video)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`producao-de-video`](https://github.com/clubmartech/skill-producao-de-video)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.

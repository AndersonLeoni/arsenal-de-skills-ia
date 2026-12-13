# Guia de utilização — Arsenal de Skills de IA

Atualizado em 13/12/2026. Este repositório é o banco de dados do projeto:
catálogo do radar, relatórios, guia em PDF, modelo e roteiros dos episódios.
As skills instaladas ficam no ambiente do agente; aqui ficam curadoria,
status honesto e crédito dos autores.

## Como pedir no chat (o jeito mais simples)

Você não precisa decorar nome de skill. Peça pelo resultado:

- "Faz um carrossel analisando esse concorrente: <link>" → competitor-carousel
- "Transforma essa foto num pôster de cinema" → cinematic-poster
- "Anima essas fotos em paper-cut" → paper-cut-animation
- "Faz um livro pop-up de papel com essas cenas" → paper-pop-up-book
- "Confere se o post agendado entrou no ar" → verify-scheduled-posts
- "Corta esse vídeo, tira os silêncios" → ffmpeg-video-tools / auto-editor
- "Tira os melhores trechos desse vídeo do YouTube" → youtube-clipper
- "Escreve o prompt de vídeo dessa cena" → video-prompt-film
- "Anima esse card/texto com motion" → bang-motion
- "Planeja os posts da semana do @anderson.leoni" → instagram-content-agent
- "Gera um efeito sonoro pra esse reel" → earshot
- "Depura essa página no Chrome" → chrome-devtools-mcp
- "Reescreve esse texto sem cara de IA / com gancho" → content-skills (artemnovitckii)
- "Copia essa animação de referência" → reanimate
- "Usa o hallmark pra criar/auditar essa página" → hallmark

## As 10 skills do arsenal

| Skill | Pra que serve | Origem |
|---|---|---|
| competitor-carousel | Carrossel a partir de post de concorrente | própria |
| cinematic-poster | Foto → pôster cinematográfico | própria |
| paper-cut-animation | Animação paper-cut (estilo Kyoto) | própria |
| paper-pop-up-book | Livro pop-up de papel animado | própria |
| verify-scheduled-posts | Conferir se agendado publicou de verdade | própria |
| ffmpeg-video-tools | Edição de vídeo com ffmpeg | adaptada MIT (kajisho5) |
| youtube-clipper | Cortes de vídeos do YouTube | adaptada MIT (op7418) |
| video-prompt-film | Prompts de vídeo estilo filme | adaptada MIT (masonmosen) |
| bang-motion | Motion graphics | adaptada MIT (Bang Tutorial) |
| instagram-content-agent | Agente de conteúdo Instagram | adaptada MIT (Jakeschincariol) |

Créditos completos em `CREDITS.md`.

## Instaladas em 13/12/2026 (radar)

| Skill | Pra que serve | Licença |
|---|---|---|
| earshot (Leonxlnx/earshot) | Efeitos sonoros gerados em código, CPU local | MIT |
| auto-editor (WyattBlue/auto-editor) | Corta silêncios/trechos parados de vídeo (CLI Nim) | Unlicense |
| chrome-devtools-mcp (ChromeDevTools) | Agente depura páginas no Chrome via MCP | Apache-2.0 |
| content-skills (artemnovitckii) | Escrita: gancho, storytelling, anti-IA, voz | MIT |
| reanimate (NiazMorshed2007) | Reproduz animação de referência frame a frame | MIT |

Ressalvas honestas: instaladas como skill/referência operacional; a ferramenta
upstream roda quando a tarefa pedir, depois de ler o README atual. Reanimate
baixa ~250 MB na primeira execução. Chrome DevTools MCP coleta estatísticas
por padrão (desligável) e expõe o navegador ao cliente MCP. `video-to-skill`
ficou de fora: vários repositórios homônimos e o post não identificava o dono.

## Radar de repositórios

- Varredura no Instagram todo dia às 8h, 12h e 22h (America/Sao_Paulo).
- Entrega lista ranqueada (máx. 20) com menções, descrição e veredito:
  vale instalar / talvez / não faz sentido / já instalado.
- Nada é instalado sem aprovação. Itens entram em `radar/CATALOGO.md`
  (118 itens em 13/12/2026) com status: instalado, em avaliação,
  só no radar ou descartado. Relatórios em `radar/relatorios/`.
- Para pedir fora do horário: "roda o radar agora" ou mande o link de um
  reel: "temos essas skills? vale instalar?".

## Episódios do Crimson

Calendário de constância:

- **Segunda:** carrossel de livro + reel de ferramentas de IA
- **Sexta:** reel de ferramentas de IA
- **Quinta:** TBT
- Foto única/carrossel da vida quando houver momento; stories de treino,
  periodização e conclusão de livro quando aplicado.

Formato do reel (detalhes em `episodios/MODELO-REEL.md`): Crimson falando
na abertura (voz gerada junto da animação, sincronia labial; máx. 2
tentativas por trecho), 5 categorias × 2 itens = 10 numerados, cards
narrados com a Voz A (masculina pt-BR relaxada), fechamento salvar +
comentar SKILLS + pergunta. Status honesto sempre: nunca fingir teste.

Preparo domingo e quinta às 20h para aprovação; publicação segunda/sexta
às 9h só com aprovação do texto e da mídia exatos. Depois de publicar,
conferir no ar (agendamento aceito não é prova) e migrar a automação.

## PDF e ManyChat

- Guia em PDF: `guia/arsenal-guia.pdf` — 10 destaques do episódio nas
  5 categorias, selos de status, links e guia geral de instalação de skills.
- Link direto para a DM:
  https://raw.githubusercontent.com/AndersonLeoni/arsenal-de-skills-ia/main/guia/arsenal-guia.pdf
- ManyChat sempre no plano grátis: automação "Auto-DM de links dos
  comentários", gatilho SKILLS/skills/Skills, uma publicação específica
  por vez — ao publicar episódio novo, migrar a automação para ele e
  manter a DM com o link do PDF.

## Instalar uma skill (resumo)

Skill = pasta com `SKILL.md`. Baixe/clone o repositório, leia o que ela
executa, coloque a pasta no diretório de skills da ferramenta
(ex.: Codex `~/.codex/skills/`, Claude Code `~/.claude/skills/`; no Muse,
peça no chat "instala essa skill: <link>"), reabra a ferramenta e teste
com um pedido simples. Cuidados: licença, scripts, API keys pagas e
downloads pesados — o passo a passo completo está no PDF.

## Regras da casa

- Nada publica sem aprovação do texto/mídia exatos; conferir no ar depois.
- Máx. 5 hashtags por post; legenda na voz do Anderson.
- Curadoria com crédito; nunca copiar código de item não instalado;
  licenças não-comerciais e AGPL ficam fora do arsenal.
- Voz do Crimson: paulista e natural; refinando episódio a episódio.

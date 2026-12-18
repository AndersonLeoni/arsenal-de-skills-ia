# Episódio 3 do Crimson — As que ficaram de fora

Publicação prevista: segunda 21/12/2026 às 9h (@anderson.leoni). **Não publicado nem agendado — aguardando aprovação.**
Palavra-chave: **REPO** (nunca SKILLS). Crimson apresenta-se só como "Crimson", pixel art atual (caveira azul, capuz vermelho, candelabro).

## Itens (5 categorias × 2)

### DESIGN SEM CARA DE IA — em vez de página genérica
1. **Impeccable** — vocabulário de design pro agente revisar a página — SÓ NO RADAR • 18 menções — Apache-2.0 — pbakaus/impeccable — https://github.com/pbakaus/impeccable — a mais falada das que ficaram de fora; no radar por duplicar ferramentas de design já instaladas.
2. **Emil Kowalski skills** — easing e motion fino de interface — INSTALADA • 7 menções — MIT — emilkowalski/skills — https://github.com/emilkowalski/skills — instalada como skill operacional `emil_design_motion`; upstream não executado.

### VÍDEO NO RITMO — em vez de cortar tudo na mão
3. **AutoClip** — vídeo longo virando corte vertical com legenda e capa — INSTALADA • 4 menções — MIT — zhouxiaoka/autoclip — https://github.com/zhouxiaoka/autoclip
4. **Librosa** — BPM e batidas pra cortar o reel no ritmo da trilha — INSTALADA • 3 menções — ISC — librosa/librosa — https://github.com/librosa/librosa — skill operacional `librosa_beat_cuts`; upstream não executado.

### AGENTE TRABALHANDO — em vez de decidir e depurar na mão
5. **Grill Me** — entrevista em rodadas pra afiar plano/decisão — INSTALADA • 13 menções — MIT — mattpocock/skills — https://github.com/mattpocock/skills
6. **Chrome DevTools MCP** — agente inspeciona e depura página — INSTALADA • 2 menções — Apache-2.0 — ChromeDevTools/chrome-devtools-mcp — https://github.com/ChromeDevTools/chrome-devtools-mcp

### CONTEÚDO — em vez de travar no post em branco
7. **open-seo** — SEO open source; aviso honesto: dados exigem chave DataForSEO paga — INSTALADA • 5 menções — MIT — every-app/open-seo — https://github.com/every-app/open-seo — só referência, nenhuma chave paga.
8. **content-skills (artemnovitckii)** — gancho, storytelling e voz pra escrita — INSTALADA • 2 menções — MIT — artemnovitckii/content-skills — https://github.com/artemnovitckii/content-skills

### EXPLICAR VISUAL — em vez de slide parado
9. **Archify** — ideia/plano virando diagrama interativo em HTML — INSTALADA • 8 menções — Apache-2.0 — tt-a1i/archify — https://github.com/tt-a1i/archify
10. **Animate** — explainer animado em código, aprovação antes do render — INSTALADA • 1 menção — MIT — cth9191/animate — https://github.com/cth9191/animate — skill operacional `animate_canvas`; upstream não executado.

## Falas

**Abertura falante** (gerada junto da animação, 1 tentativa usada de no máximo 2):
> Sou o Crimson. Episódio três: as mais faladas que ficaram de fora, e o que a gente instalou na semana. Status honesto em cada card.

**Narração dos cards** (Voz A, avocado_v2:vdc_31875_pt_br, pt-BR; grafia fonética proposital):
> Design sem cara de IA. Um, Impécabol, vocabulário de design pro agente revisar a página antes de publicar. Só no radar, dezoito menções. Dois, skills do Émil Kováuski, movimento fino de interface, instalada aqui. Vídeo no ritmo: três, ÁutoClip, vídeo longo virando corte vertical com legenda. Quatro, Librósa, acha a batida da música pra cortar o reel no ritmo. Agente trabalhando: cinco, Gril Mi, entrevista em rodadas pra afiar o plano antes de construir. Treze menções, instalada. Seis, Crome DevTuls, o agente inspeciona e depura a página. Conteúdo: sete, ôpen ésse-e-ó, SEO aberto, com o aviso: os dados pedem chave paga. Oito, skills de conteúdo do Artem, gancho, história e voz. Explicar visual: nove, Árkifai, ideia virando diagrama interativo. Dez, Ânimeit, explainer animado em código, com aprovação antes de renderizar. Salva esse vídeo. Comenta répo que eu mando o guia em PDF, com link, licença e status de cada uma. Qual dessas você testaria primeiro?

## Produção / verificação

- Abertura: **1 tentativa** de geração (media.generate_video, referência = avatar atual), aprovada visualmente (caveira azul, capuz vermelho, candelabro, sem texto na tela); ajustada para 1080×1920 (`abertura-1080.mp4`, 10,0s).
- Narração: 74,44s; tempos de cena proporcionais aos caracteres de cada trecho (cenas em 0–16,4 / 16,4–27,9 / 27,9–42,0 / 42,0–52,9 / 52,9–64,0 / fechamento 64,0–74,4s dos cards).
- Pronúncia conferida por transcrição local (faster-whisper, modelo tiny, pt): abertura transcrita praticamente exata; na narração, "comenta repo" reconhecido corretamente e os nomes saíram reconhecíveis (Impeccable, AutoClip, Grill Me, Chrome DevTools, Open SEO). Erros restantes são do modelo tiny (ex.: "mansões" por "menções", "esqueus" por "skills"), sem erro claro de pronúncia que justificasse regeração. Transcrições em `transcricao-narracao-cards.txt` e `transcricao-abertura-1080.txt`. Limitação honesta: modelo tiny é aproximado — a conferência final de ouvido é do Anderson na aprovação.
- Final: `ep03-final.mp4` 1080×1920, H.264/AAC 48kHz, 84,46s (abertura 10,0s + cards 74,44s).
- Folha de contato `ep03-frames.jpg` (abertura, card Design, card Conteúdo/open-seo com aviso de chave paga, fechamento grade + COMENTA REPO + pergunta, capa) conferida visualmente: texto legível, sem corte, avatar correto.
- PDF `arsenal-guia-ep03.pdf`: 7 páginas (capa + 5 categorias + guia geral de instalação), sem mencionar gatilho/ManyChat; conferido visualmente página a página.
- Capa `ep03-cover.jpg` 1080×1920 com "EP. 3 • AS QUE FICARAM DE FORA" + Crimson + COMENTA REPO.
- Scripts: `build_ep03.py` (cards), `build_pdf.py` (PDF), adaptados do ep. 2.

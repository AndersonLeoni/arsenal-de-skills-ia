# Episódio 4 do Crimson — Instaladas na semana

Publicação prevista: quinta 24/12/2026, 9h (@anderson.leoni). Produzido antecipado, aguardando aprovação. Nada publicado nem agendado.

Palavra-chave: **REPO** (nunca SKILLS). Crimson apresenta-se só como "Crimson", pixel art atual (caveira azul, capuz vermelho, candelabro), sem redesenho.

## Abertura falante (1 tentativa de geração usada, de no máximo 2)

Frase exata: "Sou o Crimson. Episódio quatro, véspera de Natal: dez instaladas na semana, sem fingir teste. Status honesto em cada card."

Gerada com media.generate_video a partir do avatar atual (`~/workspace/avatars/avatar-1797032196364094026-1.webp`), voz masculina paulista gerada junto da animação (sem narração separada sobre o close). Original quadrado 960x960 ajustado para 1080x1920 com fundo desfocado da própria cena + faixa de título "EP. 4 • INSTALADAS NA SEMANA" (`abertura-1080.mp4`, 10,0s). Transcrição (faster-whisper small, pt): "Sou o Crimson. Episódio 4, véspera de Natal, 10 instaladas na semana sem fingir teste. Estato honesto em cada card." — "Estato" é leitura do transcritor para "Status"; frase íntegra e na ordem.

## Narração dos cards (Voz A aprovada)

Voz `avocado_v2:vdc_31875_pt_br`, pt_BR, tomada contínua. Texto com grafia fonética proposital:

"Identidade e estilo. Um, Logo Design, logo e kit de identidade em vetor, com aprovação no caminho. Dois, ibélik, extrai paleta e fonte de uma referência e vira código. Vídeo: três, Rianimeit, copia animação quadro a quadro. Quatro, Clód Vídeo, o agente assiste ao vídeo e destila o que importa. Som e corte: cinco, írshot, efeito sonoro gerado em código, no seu computador. Seis, auto-editor, corta silêncio e trecho parado. Criação visual: sete, Pêipercraft, cena de papel pop-up com sombra e dobradiça. Oito, Píxelcor, pixel art em camadas com luz calculada. Aprender e proteger: nove, Tutor Socrático, uma pergunta por vez até você dominar o tema. Dez, inspetor de skills da NVIDIA, escaneia a skill antes de instalar. Salva esse vídeo. Comenta répo que eu mando o guia em PDF, com link, licença e status de cada uma. Qual entra no seu arsenal primeiro?"

Conferência de pronúncia: ver seção no fim deste arquivo.

## Itens (5 categorias x 2, nesta ordem)

Todos instalados aqui como skill operacional; upstream nem sempre executado — status honesto em cada card e no PDF, sem fingir teste.

### Identidade e estilo — em vez de logo e paleta no chute
1. **Logo Design Skill** — logo e kit de identidade em SVG com aprovação. INSTALADA • 3 menções • MIT • kaankiziltug/logo-design-skill • https://github.com/kaankiziltug/logo-design-skill — Justificativa: identidade visual sem depender de ferramenta fechada.
2. **ibelick/skills** — extrai paleta/fontes de referência e vira código. INSTALADA • 2 menções • MIT • ibelick/skills • https://github.com/ibelick/skills — Justificativa: partir de uma referência real em vez de chutar estilo.

### Vídeo — em vez de assistir e copiar na mão
3. **Reanimate** — copia animação de site/vídeo quadro a quadro. INSTALADA • 3 menções • MIT • NiazMorshed2007/reanimate • https://github.com/NiazMorshed2007/reanimate — Justificativa: aprender animação medindo, não no olho.
4. **Claude Video /watch** — agente assiste ao vídeo: frames + transcrição. INSTALADA • 2 menções • MIT • bradautomates/claude-video • https://github.com/bradautomates/claude-video — Skill operacional claude_video_watch; upstream não executado. Justificativa: vídeo vira material de trabalho pro agente.

### Som e corte — em vez de caçar efeito e cortar silêncio na mão
5. **earshot** — efeitos sonoros gerados em código, CPU local. INSTALADA • 2 menções • MIT • Leonxlnx/earshot • https://github.com/Leonxlnx/earshot — Justificativa: som gerado na hora, local, sem caçar banco de sons.
6. **auto-editor** — corta silêncios e trechos parados de vídeo. INSTALADA • 2 menções • Unlicense • WyattBlue/auto-editor • https://github.com/WyattBlue/auto-editor — Justificativa: o corte chato sai da mão e vira comando.

### Criação visual — em vez de imagem genérica
7. **Papercraft** — cenas pop-up de papel com dobradiças e sombras. INSTALADA • 1 menção • MIT • xikhar/papercraft • https://github.com/xikhar/papercraft — Skill operacional papercraft_pop_up; upstream não executado. Justificativa: estilo próprio em vez de imagem genérica.
8. **Pixelcore** — pixel art em camadas com luz calculada. INSTALADA • 1 menção • MIT • xikhar/pixelcore • https://github.com/xikhar/pixelcore — Skill operacional pixelcore; upstream não executado. Justificativa: pixel art com volume, no espírito do próprio Crimson.

### Aprender e proteger — em vez de estudar e instalar no escuro
9. **Socratic Tutor** — uma pergunta por vez até dominar o tema. INSTALADA • 1 menção • MIT • janestreet/agent_skills • https://github.com/janestreet/agent_skills — Skill operacional socratic_tutor. Justificativa: estudo ativo, aprendendo respondendo.
10. **SkillSpector (NVIDIA)** — escaneia a skill antes de instalar. INSTALADA • 2 menções • Apache-2.0 • NVIDIA/SkillSpector • https://github.com/NVIDIA/SkillSpector — Justificativa: quem instala skill toda semana precisa de um porteiro.

## Fechamento

Grade com os 10 + botão COMENTA REPO pulsando + "guia em PDF na DM • link, licença e status" + pergunta "Qual entra no seu arsenal primeiro?".

## Arquivos

- `ep04-final.mp4` — abertura + cards, 1080x1920, H.264/AAC
- `ep04-cover.jpg` — capa 1080x1920 (frame da abertura com título)
- `arsenal-guia-ep04.pdf` — capa + 5 páginas de categoria + guia geral de instalação (7 páginas, sem menção a gatilho/ManyChat)
- `legenda.txt` — legenda exata aprovada no roteiro de produção
- `build_ep04.py` / `build_pdf.py` — pipeline adaptado do ep. 2
- `abertura-1080.mp4`, `ep04-cards.mp4`, `narracao-cards*.mp3` — intermediários

## Conferência de pronúncia

Transcrição local com faster-whisper (instalado em venv próprio para esta conferência), pt-BR:

- Abertura (modelo small): frase íntegra e na ordem — "Sou o Crimson. Episódio 4, véspera de Natal, 10 instaladas na semana sem fingir teste. [Status] honesto em cada card."
- Narração v1 (modelo small): nomes reconhecidos (Logo Design, ibelick, Reanimate, Claude Video, earshot, Papercraft, Pixelcore, Tutor Socrático, NVIDIA), mas "auto-editor" saiu abafado ("O editor") e "répo" foi ouvido como "rapo".
- Narração v2 (1 regeração permitida, ajuste fonético "áuto-éditor" e "rêpo"): "Auto editor" e "destila" corretos no modelo small; "rapo" persistiu nesse modelo.
- Desempate com modelo medium no fechamento: ep. 2 aprovado, v1 e v2 todos ouvidos como "comenta repo" — o "rapo" era artefato do modelo small, não da voz.
- Tomada usada no vídeo final: **v2** (`narracao-cards-v2.mp3`, 63,72s), por acertar auto-editor/destila e manter o "repo" limpo no modelo maior. Limitação honesta: conferência por transcrição automática, não por ouvido humano — vale o Anderson ouvir o fechamento na aprovação, como fez no ep. 2.

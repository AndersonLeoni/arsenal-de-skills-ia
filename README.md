# 10 Skills de Conteúdo com IA

Pacote centralizado com 10 skills intermediárias e funcionais para quem cria conteúdo com agentes de IA (Codex, Muse, Claude Code e compatíveis).

A ideia é simples: em vez de caçar um repositório por post, aqui está o conjunto que eu uso de verdade, organizado, testado no meu fluxo e com o crédito de cada autor original.

## As 10 skills

| # | Skill | O que faz |
|---|-------|-----------|
| 1 | [competitor-carousel](skills/competitor-carousel/SKILL.md) | Analisa um perfil de referência e gera 10 ideias originais + carrossel de 5 slides |
| 2 | [cinematic-poster](skills/cinematic-poster/SKILL.md) | Transforma foto em pôster de filme |
| 3 | [paper-cut-animation](skills/paper-cut-animation/SKILL.md) | Foto vira cena paper-cut com zoom lento, mesma composição |
| 4 | [paper-pop-up-book](skills/paper-pop-up-book/SKILL.md) | Livro pop-up de papel animado, do prompt ao vídeo |
| 5 | [verify-scheduled-posts](skills/verify-scheduled-posts/SKILL.md) | Confere se o post agendado realmente foi ao ar |
| 6 | [ffmpeg-video-tools](skills/ffmpeg-video-tools/SKILL.md) | Edição local de vídeo/áudio: corte, 9:16, legenda, volume |
| 7 | [youtube-clipper](skills/youtube-clipper/SKILL.md) | Vídeo longo vira cortes curtos com legenda |
| 8 | [video-prompt-film](skills/video-prompt-film/SKILL.md) | Filme com IA em segmentos, com continuidade |
| 9 | [bang-motion](skills/bang-motion/SKILL.md) | Abertura, promo e tipografia animada em HTML |
| 10 | [instagram-content-agent](skills/instagram-content-agent/SKILL.md) | Reels, carrosséis, legendas, hooks e auditoria de perfil |

## Como instalar

Copie a pasta da skill que você quer para a pasta de skills do seu agente:

- **Codex:** `~/.codex/skills/` (ou `.codex/skills/` no projeto)
- **Claude Code:** `~/.claude/skills/`
- **Cursor / OpenCode:** eles encontram as cópias acima

Exemplo:

```bash
git clone https://github.com/AndersonLeoni/arsenal-de-skills-ia.git
cp -r arsenal-de-skills-ia/skills/competitor-carousel ~/.codex/skills/
```

Depois é só pedir pelo nome: *"usa a skill competitor-carousel com o perfil @fulano"*.

Algumas skills são adaptações de projetos maiores. Nesses casos, o `SKILL.md` indica o repositório original para instalar o conjunto completo de ferramentas.

## Créditos e licenças

Curadoria, organização, adaptações em português e as skills próprias são do autor deste repositório. As skills adaptadas mantêm o crédito e a licença dos autores originais — veja [CREDITS.md](CREDITS.md).

Nada aqui promete crescimento de seguidores nem controle de algoritmo. É ferramenta de trabalho, não mágica.

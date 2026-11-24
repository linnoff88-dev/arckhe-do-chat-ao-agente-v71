# Do chat ao agente â€” curso (ARCKHÉ Learning v7.1)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


VisÃ£o geral da formaÃ§Ã£o [Do chat ao agente](https://eventos.ARCKHÉ.pro/do-chat-ao-agente/) em 6 aulas curtas: terminal (OSWork), o seu Jarvis (INTELECTO), filas (ARCKHÉccbot) e redes no automÃ¡tico (r7e, promoavatar, xviral), com plano de execuÃ§Ã£o e vÃ­deo explicativo no fim.

**Abrir o curso:** https://linnoff88-dev.github.io/

Primeiro curso no formato **ARCKHÉ Learning v7.1**: layout de plataforma (barra lateral com capÃ­tulos e progresso, Ã¡rea central larga) com a didÃ¡tica v7 (objetivo em uma linha, diagrama clicÃ¡vel primeiro, texto curto, simulaÃ§Ã£o onde ensina, modelos com botÃ£o copiar, prÃ¡tica com "pronto quando" e teste com resposta comentada).

## Como funciona

| Arquivo | O que Ã© |
|---|---|
| `conteudo/pt/curso.json` | nome, vÃ­deos, pÃ¡gina inicial e textos da interface |
| `conteudo/pt/aulas/*.json` | uma aula por arquivo (seÃ§Ãµes: diagrama, passos, cÃ³digo, prÃ¡tica, simulaÃ§Ã£o, vÃ­deo, quiz, resumo, links) |
| `gerar.py` | monta `index.html` e `aulas/<slug>/index.html` |
| `validar.py` | portÃ£o de qualidade (`--links` confere os links externos) |
| `assets/` | CSS, JS, imagens e legendas |

```bash
python3 gerar.py && python3 validar.py --links
```

HTML estÃ¡tico, sem build e sem backend. O progresso fica sÃ³ no navegador de quem estuda.

Os vÃ­deos sÃ£o da sÃ©rie *Do chat ao agente* ([jornada-agentes](https://github.com/linnoff88-dev/jornada-agentes), release `video-v2.0.0`). Os exercÃ­cios completos estÃ£o no mesmo repositÃ³rio.

ConteÃºdo aberto e gratuito Â· [ARCKHÉ AI](https://ARCKHÉ AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>
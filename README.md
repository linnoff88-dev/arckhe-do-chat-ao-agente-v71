[![arckhe-do-chat-ao-agente-v71 — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-do-chat-ao-agente-v71/guia/)

# Do chat ao agente — curso (ARCKHÉ AI Learning v7.1)

Visão geral da formação [Do chat ao agente](https://linnoff88-dev.github.io/arckhe-do-chat-ao-agente-v71/guia/) em 6 aulas curtas: terminal (OSWork), o seu Jarvis (INTELECTO), filas (arckheccbot) e redes no automático (r7e, promoavatar, xviral), com plano de execução e vídeo explicativo no fim.

**Abrir o curso:** https://linnoff88-dev.github.io/arckhe-do-chat-ao-agente-v71/guia/

Primeiro curso no formato **ARCKHÉ AI Learning v7.1**: layout de plataforma (barra lateral com capítulos e progresso, área central larga) com a didática v7 (objetivo em uma linha, diagrama clicável primeiro, texto curto, simulação onde ensina, modelos com botão copiar, prática com "pronto quando" e teste com resposta comentada).

## Como funciona

| Arquivo | O que é |
|---|---|
| `conteudo/pt/curso.json` | nome, vídeos, página inicial e textos da interface |
| `conteudo/pt/aulas/*.json` | uma aula por arquivo (seções: diagrama, passos, código, prática, simulação, vídeo, quiz, resumo, links) |
| `gerar.py` | monta `index.html` e `aulas/<slug>/index.html` |
| `validar.py` | portão de qualidade (`--links` confere os links externos) |
| `assets/` | CSS, JS, imagens e legendas |

```bash
python3 gerar.py && python3 validar.py --links
```

HTML estático, sem build e sem backend. O progresso fica só no navegador de quem estuda.

Os vídeos são da série *Do chat ao agente* ([jornada-agentes](https://github.com/linnoff88-dev/arckhe-jornada-agentes), release `video-v2.0.0`). Os exercícios completos estão no mesmo repositório.

Conteúdo aberto e gratuito · [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-do-chat-ao-agente-v71/guia/)

# Do chat ao agente ê¢â¬â curso (ARCKHê Learning v7.1)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


VisêÂ£o geral da formaêÂ§êÂ£o [Do chat ao agente](https://eventos.ARCKHê.pro/do-chat-ao-agente/) em 6 aulas curtas: terminal (OSWork), o seu Jarvis (INTELECTO), filas (ARCKHêccbot) e redes no automêÂ¡tico (r7e, promoavatar, xviral), com plano de execuêÂ§êÂ£o e vêÂ­deo explicativo no fim.

**Abrir o curso:** https://linnoff88-dev.github.io/

Primeiro curso no formato **ARCKHê Learning v7.1**: layout de plataforma (barra lateral com capêÂ­tulos e progresso, êÂ¡rea central larga) com a didêÂ¡tica v7 (objetivo em uma linha, diagrama clicêÂ¡vel primeiro, texto curto, simulaêÂ§êÂ£o onde ensina, modelos com botêÂ£o copiar, prêÂ¡tica com "pronto quando" e teste com resposta comentada).

## Como funciona

| Arquivo | O que êÂ© |
|---|---|
| `conteudo/pt/curso.json` | nome, vêÂ­deos, pêÂ¡gina inicial e textos da interface |
| `conteudo/pt/aulas/*.json` | uma aula por arquivo (seêÂ§êÂµes: diagrama, passos, cêÂ³digo, prêÂ¡tica, simulaêÂ§êÂ£o, vêÂ­deo, quiz, resumo, links) |
| `gerar.py` | monta `index.html` e `aulas/<slug>/index.html` |
| `validar.py` | portêÂ£o de qualidade (`--links` confere os links externos) |
| `assets/` | CSS, JS, imagens e legendas |

```bash
python3 gerar.py && python3 validar.py --links
```

HTML estêÂ¡tico, sem build e sem backend. O progresso fica sêÂ³ no navegador de quem estuda.

Os vêÂ­deos sêÂ£o da sêÂ©rie *Do chat ao agente* ([jornada-agentes](https://github.com/linnoff88-dev/jornada-agentes), release `video-v2.0.0`). Os exercêÂ­cios completos estêÂ£o no mesmo repositêÂ³rio.

ConteêÂºdo aberto e gratuito êÂ· [ARCKHê AI](https://ARCKHê AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>
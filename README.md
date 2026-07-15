# Presentación "El Pato" 🐴 — *apresentação como código*

Projeto de apresentação de espanhol (Fisk, Módulo 2) construído no estilo
**"presentation as code"** (inspirado no repositório do Fábio Akita), usando
[Marp](https://marp.app): você escreve **Markdown** e gera **HTML, PDF e PPTX**.

## Como funciona (o método)

O segredo é **separar responsabilidades** em arquivos, cada um com um papel:

| Arquivo | Papel |
|---|---|
| `IDEA.md` | O **brief**: objetivo, público, restrições, estrutura. Escrito ANTES dos slides. |
| `CLAUDE.md` | As **regras** para o agente (idioma, tom, limite de texto, workflow). |
| `slides/el-pato.md` | O **deck** em Marp (o que se vê). |
| `guion/guion.md` | O **roteiro falado** em espanhol (o que se diz) + ajuda de pronúncia. |
| `research/fuentes.md` | **Fontes** e fatos verificados (pra não alucinar). |
| `themes/pato.css` | O **tema** visual. |

**Regra de ouro:** slides ↔ guión ↔ presenter notes se movem **juntos**.

## Comandos

```bash
bin/serve    # previsualizar en el navegador (http://localhost:8080), con recarga
bin/build    # exportar a HTML, PDF y PPTX en build/
```

> Requer Node + `npx` (usa `@marp-team/marp-cli` sob demanda, sem instalar nada global)
> e o Google Chrome para exportar PDF/PPTX. Ajuste `CHROME_PATH` no `bin/build` se necessário.

## Para apresentar
- **Ensaiar** com `guion/guion.md`.
- **Apresentar** abrindo `build/el-pato.html` (tecla `F` = tela cheia; setas navegam).
- Ou subir `build/el-pato.pptx` no Google Slides / PowerPoint.

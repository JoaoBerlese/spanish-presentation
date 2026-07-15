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

## Adicionar suas próprias imagens

1. **Salve a imagem em `assets/`** (ex.: `assets/mi-foto.jpg`). Prefira licenças
   livres: Wikimedia Commons, Unsplash, Pexels. Evite imagens remotas (URL): quebram
   o PDF/PPTX.
2. **No slide** (`slides/el-pato.md`), logo depois do `<!-- _class: ... -->`, ponha:
   ```markdown
   ![bg right:42% cover](../assets/mi-foto.jpg)
   ```
   - `bg` = fundo · `right:42%` = ocupa 42% à direita (pode ser `left`, ou mudar o %).
   - `cover` = preenche recortando · `contain` = mostra a imagem inteira.
3. **Se for CC BY**, some o crédito na linha do slide de cierre e anote em
   `research/fuentes.md` (qual foto → qual slide).
4. Rode `bin/build` e **cheque o PDF** (é mais rígido que o HTML).

> As fotos atuais estão em `assets/pato-*.jpg`. Para trocar uma, basta apontar o
> `![bg ...]` para outro arquivo — ou substituir o arquivo mantendo o mesmo nome.

## Para apresentar
- **Ensaiar** com `guion/guion.md`.
- **Apresentar** abrindo `build/el-pato.html` (tecla `F` = tela cheia; setas navegam).
- Ou subir `build/el-pato.pptx` no Google Slides / PowerPoint.

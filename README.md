# 🎄 Feliz Natal — árvore de Natal 3D em ASCII

Uma árvore de Natal em 3D desenhada só com caracteres de texto, girando no navegador, com pisca-pisca, neve e uma mensagem de **FELIZ NATAL**.

### 👉 [Abrir o site](https://g-espindula97.github.io/feliz-natal/?v=presente)

---

## Mande pra alguém

Coloque `?para=Nome` no fim do link e a mensagem sai personalizada:

```
https://g-espindula97.github.io/feliz-natal/?para=Família
```

Ou abra o site, toque em **✎** e digite o nome: o link já fica copiado.

## O que tem

- 🎁 Tela de presente: ao tocar para abrir, a animação começa junto com a música
- 🌲 Árvore 3D feita de partículas, projetada em uma grade de caracteres ASCII
- ✨ Pisca-pisca, bolinhas, guirlanda dourada e estrela no topo
- ❄️ Neve e estrelas ao fundo
- 🔤 "FELIZ NATAL" gerado em ASCII a partir de um texto desenhado em canvas
- 💻 Janela de código mostrando o próprio código-fonte do site
- 🎵 Jingle Bells (domínio público) tocado com Web Audio, sem arquivo de áudio; começa ao abrir o presente e pode ser pausada

## Código-fonte

Tudo está em um único arquivo: [`index.html`](index.html), com HTML, CSS e JavaScript puro, sem bibliotecas.

Como funciona, resumido:

1. **Partículas** — milhares de pontos são sorteados na superfície de um cone (agulhas), numa espiral (guirlanda) e em pontos soltos (bolinhas e luzes).
2. **Rotação 3D** — a cada quadro, cada ponto é girado no eixo Y, inclinado um pouco para a câmera e projetado em perspectiva.
3. **Grade ASCII** — a tela é dividida em células do tamanho de uma letra. Cada ponto cai em uma célula, e um *z-buffer* garante que só o ponto mais à frente aparece.
4. **Luz** — o brilho de cada ponto vem do ângulo em relação a uma luz fixa e escolhe o caractere na rampa `.:-=+*#%@`.
5. **Texto** — "FELIZ NATAL" é desenhado em um canvas escondido, e cada célula vira `#`, `%`, `*` ou `+` conforme o quanto ficou coberta.

### Rodar localmente

Basta abrir o `index.html` no navegador.

---

Criado por **Espindula** ✦

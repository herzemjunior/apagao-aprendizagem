# Apagao na Sala

Jogo web educativo sobre personalizacao da aprendizagem, feito em HTML, CSS e JavaScript.

## Arquivos necessarios

- `index.html`
- `ifac_logo.png`

Mantenha os dois arquivos na mesma pasta no GitHub.

## Como publicar no GitHub Pages

1. Crie um repositorio no GitHub.
2. Envie `index.html` e `ifac_logo.png` para a raiz do repositorio.
3. No GitHub, acesse `Settings > Pages`.
4. Em `Build and deployment`, selecione a branch principal e a pasta raiz.
5. Aguarde o GitHub gerar o link publico.

## Como incorporar no Moodle

Depois que o GitHub Pages gerar a URL, use um iframe como este:

```html
<iframe
  src="https://SEU-USUARIO.github.io/SEU-REPOSITORIO/"
  width="100%"
  height="720"
  style="border:0; max-width:100%;"
  allow="autoplay"
  allowfullscreen>
</iframe>
```

Substitua `SEU-USUARIO` e `SEU-REPOSITORIO` pelos dados do seu GitHub.

## Observacao

O jogo nao depende de bibliotecas externas. Os sons sao gerados pelo proprio navegador.

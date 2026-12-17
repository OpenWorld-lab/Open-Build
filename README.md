<p align="center"><img src="docs/banner.png" alt="Open Build" width="100%"></p>

<p align="center"><img src="brand/logo.png" width="96" alt="Open World"></p>

<h1 align="center">Open Build</h1>
<p align="center"><b>Como se constrói no Open World.</b><br>A identidade visual e o padrão de qualidade de todos os projetos.</p>

---

Tudo que sai do **Open World — your universe, open source** nasce daqui. Quem abre qualquer projeto tem que reconhecer a família na hora, e nada chega ao PC de ninguém sem passar pelo mesmo nível de cuidado.

## O que tem aqui

| | |
| --- | --- |
| [**brand/BRAND.md**](brand/BRAND.md) | O estilo: cores, degradê da logo, cantos, sombras, letras, movimento e o jeito de escrever. |
| [**brand/tokens.json**](brand/tokens.json) | Todos os valores, para apps (31 cores no escuro e 31 no claro, cantos, sombras, fontes, animações). |
| [**brand/tokens.css**](brand/tokens.css) | Os mesmos valores como variáveis CSS, mais as peças básicas (`.card`, `.btn-primary`, `.pill`, `.micro-label`, `.gradient-text`, `.page-enter`), para sites. |
| [**brand/logo.png**](brand/logo.png) | A marca: o anel em degradê. |
| [**tools/brand_tokens.py**](tools/brand_tokens.py) | Gera os `tokens` a partir das cores do Open Optimizer. |
| [**QUALITY.md**](QUALITY.md) | O padrão de qualidade: o portão automático que trava a publicação e o que conferir antes de cada envio. |

## Como usar num projeto

**Site:** copie `brand/tokens.css` e comece a página assim:

```html
<html data-theme="dark">
<head><link rel="stylesheet" href="tokens.css"></head>
<body>
  <div class="card page-enter">
    <span class="micro-label">Novidade</span>
    <h2 class="gradient-text">Open Optimizer</h2>
    <button class="btn-primary">Baixar</button>
  </div>
</body>
</html>
```

Troque para `data-theme="light"` no modo claro. Quem pede menos movimento no sistema não vê animação.

**App:** leia as cores de `brand/tokens.json` em vez de escrever cores soltas no código.

**Antes de publicar:** siga o [QUALITY.md](QUALITY.md). Se uma etapa não passa, não publica.

## De onde vêm as cores

O [Open Optimizer](https://github.com/OpenWorld-lab/Open-Optimizer) é a fonte: as cores saem do código dele (`src/ui.rs`). Com ele clonado ao lado deste repositório, `python tools/brand_tokens.py` lê a paleta de lá e grava os `tokens` aqui. Por isso não se edita `tokens.json` nem `tokens.css` à mão. O workflow [`brand.yml`](.github/workflows/brand.yml) refaz essa conta no GitHub a cada envio e todo dia, e avisa (fica vermelho) se o app e a identidade daqui ficarem diferentes.

## Projetos

- [**Open Optimizer**](https://github.com/OpenWorld-lab/Open-Optimizer): deixa o Windows mais rápido, com cada ajuste explicado e reversível.

## Licença

Código aberto, sob a licença **MIT** ou a **Apache 2.0**, à sua escolha ([LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE)).

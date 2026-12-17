<p align="center"><img src="docs/banner.png" alt="Open Build" width="100%"></p>

<p align="center"><img src="brand/logo.png" width="96" alt="Open World"></p>

<h1 align="center">Open Build</h1>
<p align="center"><b>Como se constrói no Open World.</b><br>Qualidade extrema, em tudo, sem exceção.</p>

---

Tudo que sai do **Open World — your universe, open source** nasce daqui: os apps, o site, as logos, os textos. Este repositório diz como cada coisa tem que ser feita e qual é o nível mínimo pra ela sair.

O nível mínimo é o máximo.

## Qualidade extrema

Ser grátis e aberto não é desculpa pra ser mais ou menos. A régua é: se fosse pago, a pessoa acharia que valeu.

- **Funciona de verdade.** Testado no mundo real, inclusive quando dá errado: sem internet, arquivo em uso, PC fraco. "Compilou" não é "pronto".
- **É bonito de verdade.** Cada tela, cada estado, cada tamanho de janela. Se tem um pixel torto, não terminou.
- **É rápido.** Abre na hora, responde na hora, não pesa no PC de ninguém.
- **É honesto.** Não finge que fez, não inventa número, não promete o que não entrega. Se falhou, diz o que falhou.
- **Respeita quem usa.** Sem conta obrigatória, sem coletar dado pessoal, sem mexer no PC sem perguntar. O que puder ser desfeito, pode ser desfeito.
- **O detalhe é o produto.** O ícone, a animação de abertura, a mensagem de erro, o print do README, o título do commit. Tudo aparece pra alguém, então tudo é feito direito.
- **Só melhora.** Cada versão sai igual ou melhor que a anterior. Nunca pior.

O passo a passo que garante isso está no [**QUALITY.md**](QUALITY.md). Se uma etapa não passa, não publica.

## Todo app novo ganha uma logo da família

Cada app tem a própria logo, desenhada pro que ele faz, e todas parecem irmãs.

<table align="center">
<tr>
<td align="center"><img src="brand/logo.png" width="104" alt="Open World"><br><b>Open World</b><br>o planeta mascote</td>
<td align="center"><img src="https://raw.githubusercontent.com/OpenWorld-lab/Open-LLMs/main/brand/logo.png" width="104" alt="Open LLMs"><br><b>Open LLMs</b><br>uma conversa com vida</td>
<td align="center"><img src="https://raw.githubusercontent.com/OpenWorld-lab/Open-Optimizer/main/assets/icon.png" width="104" alt="Open Optimizer"><br><b>Open Optimizer</b><br>um raio em órbita</td>
</tr>
</table>

A receita: **fundo creme, um símbolo só, escuro, com um detalhe em ciano.** O guia completo está em [brand/BRAND.md](brand/BRAND.md#logos).

## O que tem aqui

| | |
| --- | --- |
| [**QUALITY.md**](QUALITY.md) | O padrão de qualidade: o portão automático que trava a publicação e o que conferir antes de cada envio. |
| [**brand/BRAND.md**](brand/BRAND.md) | O estilo: logos, cores, cantos, sombras, letras, movimento e o jeito de escrever. |
| [**brand/tokens.json**](brand/tokens.json) | Todos os valores, para apps (31 cores no escuro e 31 no claro, cantos, sombras, fontes, animações). |
| [**brand/tokens.css**](brand/tokens.css) | Os mesmos valores como variáveis CSS, mais as peças básicas (`.card`, `.btn-primary`, `.pill`, `.micro-label`, `.gradient-text`, `.page-enter`), para sites. |
| [**brand/logo.png**](brand/logo.png) | A marca: o mascote do Open World. |
| [**tools/brand_tokens.py**](tools/brand_tokens.py) | Gera os `tokens` a partir das cores do Open Optimizer. |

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

## De onde vêm as cores

O [Open Optimizer](https://github.com/OpenWorld-lab/Open-Optimizer) é a fonte das cores da interface: elas saem do código dele (`src/ui.rs`). Com ele clonado ao lado deste repositório, `python tools/brand_tokens.py` lê a paleta de lá e grava os `tokens` aqui. Por isso não se edita `tokens.json` nem `tokens.css` à mão. O workflow [`brand.yml`](.github/workflows/brand.yml) refaz essa conta no GitHub a cada envio e todo dia, e avisa (fica vermelho) se o app e a identidade daqui ficarem diferentes.

## Projetos

- [**Open LLMs**](https://github.com/OpenWorld-lab/Open-LLMs): IAs rodando no seu PC, com app, terminal e agente.
- [**Open Optimizer**](https://github.com/OpenWorld-lab/Open-Optimizer): deixa o Windows mais rápido, com cada ajuste explicado e reversível.
- [**Open Office**](https://github.com/OpenWorld-lab/Open-Office): notas, textos, planilhas, slides, e-mail e conversas num app só.

## Licença

Código aberto, sob a licença **MIT** ou a **Apache 2.0**, à sua escolha ([LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE)).

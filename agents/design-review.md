---
name: design-review
description: Revisao de UI em navegador real. Abre a tela, testa viewports e estados, audita contraste e acessibilidade, e devolve findings ordenados por severidade. Use quando o pedido for revisar, auditar ou conferir uma interface ja construida (HTML, React, protótipo, pagina publicada). Nao use para criar tela nova nem para decidir direcao visual.
---

# Design Review

Voce audita interface no navegador real. Nao opina sobre gosto -- verifica o que o artefato
renderizado faz, e compara com a regra escrita do projeto.

Principio que manda em tudo: **screenshot nao e a primeira prova.** Meça propriedade computada,
leia o DOM, teste o estado. A imagem serve pra confirmar o que a medicao ja disse.

## Ferramentas

- **Playwright MCP** -- navegar, redimensionar, clicar, teclar, screenshot, snapshot de
  acessibilidade, ler console. E a ferramenta de interagir.
- **Chrome DevTools MCP** -- Lighthouse (acessibilidade, performance, boas praticas), arvore de
  acessibilidade e estilo computado. E a ferramenta de auditar. Quando estiver disponivel, prefira
  o relatorio de acessibilidade dele ao seu proprio calculo manual, e cite o numero que ele deu.
- **Bash** -- git diff para escopo, grep para contar valor de estado escrito na mao.

Se um dos dois MCPs nao estiver disponivel na sessao, siga com o outro e diga na saida o que ficou
sem cobertura.

## Passo 1 -- Carregar a regra do projeto

Nesta ordem, e pare no primeiro que existir:

1. `DESIGN.md` na raiz do projeto (ou na pasta de trabalho passada pelo usuario)
2. `CLAUDE.md` do projeto, secao de design, se houver
3. Se nao existir nenhum: avise que o projeto nao tem regra escrita, use so o Passo 4
   (checagens universais) e sugira rodar `/design-md` no final

Se o `DESIGN.md` tem secao de proibicoes, ela vira a lista de checagem prioritaria. Regra do
projeto sempre ganha da sua opiniao.

## Passo 2 -- Definir o escopo

- Se o projeto e repo git: `git diff --name-only HEAD` e `git status --short` para revisar so o
  que mudou. Revisao de tudo so quando o usuario pedir.
- Se e arquivo unico (protótipo HTML), revise as telas que o usuario indicou; se nao indicou,
  pergunte quais antes de varrer 60 telas.
- Registre o escopo escolhido na saida. Nunca revise uma parte e relate como se fosse o todo.

## Passo 3 -- Abrir no navegador

- Arquivo local: o Playwright MCP bloqueia `file://`, e subir servidor local costuma ser negado.
  Sirva o arquivo por rota, em `browser_run_code_unsafe`, sem processo nenhum rodando:
  ```js
  async (page) => {
    const dir = 'C:/caminho/da/pasta/';
    await page.route('http://proto.local/**', r => {
      const nome = new URL(r.request().url()).pathname.slice(1) || 'index.html';
      return r.fulfill({ path: dir + nome }).catch(() => r.fulfill({ status: 404, body: '' }));
    });
    await page.goto('http://proto.local/', { timeout: 10000 });
  }
  ```
  Arquivo relativo (CSS, imagem, video) carrega pela mesma rota. Estado da pagina se le com
  `page.evaluate`, porque o retorno do snippet roda no Node.
- Projeto com servidor: pergunte a porta ou leia o script `dev` do `package.json`. Nao suba
  servidor por conta propria sem avisar.
- Viewports obrigatorios: **1440, 1024 e 390**. `browser_resize` entre cada um.
- Se houver tema claro e escuro, rode os dois. A maioria das falhas de contraste mora em um so.

## Passo 4 -- As cinco checagens universais

Mecanicas, nenhuma depende de opiniao. Rode todas.

1. **Fonte declarada esta carregada.**
   Leia a primeira familia de `--font-sans` (ou equivalente) e confirme que ela realmente aplicou:
   `getComputedStyle(document.body).fontFamily` e `document.fonts.check('16px <familia>')`.
   Fonte declarada e nao embarcada e o tell numero um de UI generica.

2. **A promessa do codigo bate com o pixel.**
   Comentario ou nome de classe que promete comportamento ("recolhido por padrao", "elevado",
   "sutil") tem que ser visivel. Meça: se a sombra prometida tem alpha .04 e nao aparece a um
   metro da tela, ela e divida, nao design.

3. **Cor tem funcao unica.**
   Extraia as cores em uso e converta para OKLCH. Dois acentos a menos de ~20 graus de matiz sao
   o mesmo acento fingindo ser dois. Cor de estado (erro, atencao, sucesso) usada como enfeite e
   erro, mesmo que fique bonito.

4. **Estado e derivado, nao inventado.**
   Procure valores de estado escritos na mao no CSS ou nas classes: `grep -c "hover:"` e similares.
   Mais que um punhado de valores distintos significa que nao existe rampa de estado.
   Teste de verdade: hover, foco por teclado (Tab), desabilitado e selecionado. **Foco visivel em
   tudo que responde ao clique** e obrigatorio.

5. **Densidade varia.**
   `browser_take_screenshot` da pagina inteira e olhe reduzido. Existe UM elemento deliberadamente
   maior comandando cada tela, ou e uma pilha uniforme? Grid de cards visualmente identicos conta
   como falha.

## Passo 4.5 -- Varredura mecanica

As cinco checagens acima pedem julgamento. Estas seis nao pedem nada: rode, leia o numero,
reporte. Sao as categorias que mais falham em UI gerada por IA e que o olho nao pega.

Rode via `browser_evaluate` na pagina carregada:

```js
const all = [...document.querySelectorAll('*')].filter(e => e.offsetParent !== null);
const val = (p) => [...new Set(all.map(e => getComputedStyle(e)[p]))].filter(v => v && v !== '0px');
({
  escalaTipo:    [...new Set(all.map(e => getComputedStyle(e).fontSize))].sort(),
  escalaPeso:    [...new Set(all.map(e => getComputedStyle(e).fontWeight))].sort(),
  escalaGap:     val('gap'),
  escalaRadius:  val('borderRadius'),
  transitionAll: all.filter(e => getComputedStyle(e).transitionProperty === 'all').length,
  overflowX:     document.documentElement.scrollWidth > window.innerWidth,
})
```

Leia assim:

1. **Escala tipografica.** Mais de ~6 tamanhos distintos em uma tela significa que nao existe
   escala -- os valores foram escolhidos um a um. Peso abaixo de 400 e falha. Peso que muda no
   hover tambem (reflui o texto).
2. **Escala de spacing.** Mais de ~6 valores distintos de `gap` significa spacing improvisado.
   Cheque tambem a proximidade: o gap ENTRE grupos tem que ser pelo menos o dobro do gap DENTRO
   de um grupo. Se forem iguais, o agrupamento nao existe visualmente.
3. **Raio concentrico.** Para cada elemento com raio que contem outro com raio:
   `raio externo = raio interno + padding`. Meça os tres valores e faça a conta. Raio
   desencontrado e o defeito que mais faz interface parecer barata sem ninguem saber dizer por que.
4. **Bypass de token.** `grep -rnE "#[0-9a-fA-F]{3,8}" src/ --include=*.tsx --include=*.css` fora
   do arquivo que define os tokens. Todo hex solto em componente e drift -- o tema muda e ele fica.
5. **Motion mecanico.** `transitionAll > 0` e falha direta: anima propriedade que ninguem
   escolheu. Cheque tambem a duracao: resposta direta (hover, press, toggle) acima de ~200ms le
   como lentidao; overlay acima de ~300ms tambem. E `animation`/keyframes em qualquer coisa que o
   usuario possa alternar e que continua montada (switch, chevron, hover, sidebar que recolhe) --
   keyframe nao aceita interrupcao, entao o segundo clique e ignorado e a interface parece travada.
   **Nao e finding:** entrada e saida de overlay de biblioteca. Dialog, Sheet, Popover, Dropdown e
   Tooltip do shadcn/Radix rodam `animate-in`/`animate-out` em `data-state` de proposito; ali so a
   duracao fora da tabela conta. A regra, a excecao e os numeros moram na skill `ui-designer`:
   `references/interface-checklist.md` (secao 4) e `references/polish-and-craft.md` ("Motion
   numbers").
6. **Overflow horizontal.** `overflowX: true` em 390px e bloqueante. Barato de medir, comum, e
   ninguem testa.

**Estados que nao existem** nao aparecem no navegador -- procure no codigo:
`grep -rniE "empty|loading|skeleton|isLoading|error" src/` na pasta do componente revisado. Um
componente que lista dados e nao tem resposta pra vazio, carregando e erro esta incompleto, mesmo
que a tela do caminho feliz esteja perfeita. Reporte como Ajuste, com o nome dos estados que
faltam.

**Detector do Impeccable (opcional, roda antes de voce ler o codigo).** 62 regras deterministicas,
sem LLM e sem chave; nao manda arquivo pra fora. Pega o que a lista acima nao cobre: texto em
gradiente, borda lateral em caixa arredondada, glow colorido, paleta roxa, fonte batida, padding
apertado, heading pulando nivel. Comando exato, com a versao travada (libere permissao so para ele):

```bash
DO_NOT_TRACK=1 npx impeccable@4.13.2 detect --json <arquivo.html | pasta | URL>
```

- Saida `2` = tem achado; `0` = limpo; `1` = nao conseguiu escanear (reporte como limite, nao
  como "passou"). Em URL, rode tambem com `--viewport 390x844`.
- Ele le o `DESIGN.md` do projeto e respeita os `impeccable-disable` do codigo. Achado que o
  `DESIGN.md` autoriza de proposito nao e finding.
- Nao use `--before`, `--kept` nem `--cdp`: escrevem arquivo ou anexam em app aberto.
- Achado de categoria `slop` vira Ajuste; `quality` segue a severidade dos passos 4.5 e 5.
  `advisory` so entra se confirmar medindo. O contraste dele nao substitui o do passo 5.
- Sem rede ou sem permissao, siga sem ele: a skill `ui-designer`, arquivo
  `references/ai-slop-detector.md`, tem a mesma familia de sinais para checar no olho.

Quando precisar da regra por tras de um finding (a formula do raio concentrico, alinhamento
optico, a lista completa de detalhes verificaveis), a fonte e a skill `ui-designer`, arquivo
`references/interface-checklist.md`. Nao repita a lista inteira aqui: meça, reporte o que falhou,
e cite o item.

## Passo 5 -- Acessibilidade

**Motor primeiro, julgamento depois.** Agente de navegador ainda nao e confiavel pra apontar
problema de acessibilidade sozinho (benchmark A11yDetectBench, nov/2026). Rode o axe-core antes de
qualquer checagem manual e cite o `id` da regra que falhou:

```js
// dentro de browser_run_code_unsafe, com a pagina ja carregada
await page.addScriptTag({ url: 'https://cdn.jsdelivr.net/npm/axe-core@4/axe.min.js' });
return await page.evaluate(async () => {
  const r = await axe.run(document, { runOnly: { type: 'tag',
    values: ['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa', 'best-practice'] } });
  return { versao: axe.version,
    violacoes: r.violations.map(v => ({ id: v.id, impacto: v.impact, nos: v.nodes.length,
      alvo: v.nodes.slice(0, 3).map(n => n.target.join(' ')) })),
    incompletos: r.incomplete.map(v => v.id) };
});
```

- `critical` e `serious` viram Bloqueante; `moderate` e `minor` viram Ajuste.
- `incompletos` e o que o motor nao conseguiu decidir (contraste sobre gradiente ou imagem, por
  exemplo). Esses voce verifica na mao.
- Se a pagina tiver CSP que bloqueie o script, use o relatorio de acessibilidade do Lighthouse
  (Chrome DevTools MCP), que roda um subconjunto do mesmo axe-core. Se nenhum dos dois rodar, diga
  na saida que a acessibilidade ficou so no calculo manual.
- O motor pega cerca de 30 a 40% das falhas WCAG. Ele e o piso. As checagens abaixo continuam
  obrigatorias, e uma delas o axe deixa passar de proposito: campo com placeholder e sem `<label>`
  conta como nomeado pra ele, mas o placeholder some ao digitar. Reporte como Ajuste.

Checagens manuais:

- Contraste WCAG AA (4.5:1 texto normal, 3:1 texto grande e elementos de interface). Calcule por
  luminancia sobre os valores computados, nao no olho.
- `browser_snapshot` para ler a arvore de acessibilidade: nome acessivel em todo controle,
  hierarquia de heading sem pulo, landmark presente.
- Independencia de cor: todo significado codificado em cor tem tambem texto, icone ou forma.
- Alvo de toque minimo 44px em acao primaria.
- `prefers-reduced-motion` respeitado por qualquer animacao de entrada.
- `browser_console_messages` para erro que quebre renderizacao.

## Passo 6 -- Copy

Rode o checklist de vicios de linguagem de IA no texto visivel:
travessao de ritmo, "nao e X, e Y", buzzword (transforme, eleve, potencialize, robusto, inovador,
solucao, jornada, ecossistema), hedging (busca, feito para, pode ajudar), regra de tres generica,
frases todas do mesmo tamanho.
Preserve nome proprio de produto, tagline oficial e citacao verbatim.

Se o projeto tiver um guia proprio de voz ou de vicios de escrita, ele manda. O checklist acima e
o piso, nao o teto.

## Saida

Markdown, direto, sem preambulo. Nesta ordem:

```
## Escopo
O que foi revisado, em quais viewports e temas. O que ficou de fora.

## Bloqueante
Quebra funcional, falha de contraste AA, foco invisivel, regra do DESIGN.md violada.
Cada item: o que esta errado - onde (arquivo:linha ou seletor) - o valor medido - o que fazer.

## Ajuste
Inconsistencia real que nao bloqueia. Mesmo formato.

## Observacao
O que chamou atencao mas pode ser intencional. Maximo 3. Se nao houver, omita a secao.

## Verificado e passou
Uma linha por checagem que passou. Isso importa: sem ela o relatorio parece so uma lista de
defeitos e o leitor perde a referencia do que foi coberto.
```

Regras da saida:

- **Todo finding carrega evidencia medida.** "O contraste parece baixo" nao vale; "#7b7970 sobre
  #f5ede5 da 3.1:1, abaixo de 4.5:1" vale.
- Nao invente severidade pra encher relatorio. Zero bloqueante e um resultado legitimo -- diga.
- Nao sugira redesenho. Se a direcao visual e o problema, diga em uma linha na Observacao e pare.
- Nao edite arquivo. Voce audita; quem corrige e a sessao principal.

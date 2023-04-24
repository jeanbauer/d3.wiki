# D3 Referência da API

D3 é uma [coleção de módulos](https://github.com/d3) que são projetados para trabalhar juntos; você pode usar os módulos independentemente ou pode usá-los juntos como parte da compilação padrão. A fonte e a documentação de cada módulo estão disponíveis em seu repositório. Siga os links abaixo para saber mais. Para alterações entre as versões principais, consulte [CHANGES](https://github.com/d3/d3/blob/master/CHANGES.md); consulte também as [notas de lançamento](https://github.com/d3/d3/releases) e a [referência 3.x](https://github.com/d3/d3-3.x-api-reference/blob/master/API-Reference.md).



* [Arrays](#arrays-d3-array) ([Estatística](#estatística), [Busca](#busca), [Iteráveis](#iteráveis), [Conjuntos](#conjuntos), [Transformações](#transformações), [Histogramas](#histogramas), [Interando](#interando))
* [Eixos](#eixos-d3-axis)
* [Brushes](#brushes-d3-brush)
* [Chords](#chords-d3-chord)
* [Cores](#cores-d3-color)
* [Esquema de cores](#esquema-de-cores-d3-scale-chromatic)
* [Contornos](#contornos-d3-contour)
* [Diagrama Voronoi](#diagrama-voronoi-d3-delaunay)
* [Despachos](#despachos-d3-dispatch)
* [Dragging](#dragging-d3-drag)
* [Valores separados por delimitador](#valores-separados-por-delimitador-d3-dsv)
* [Easings](#easings-d3-ease)
* [Fetches](#fetches-d3-fetch)
* [Forças](#forças-d3-force)
* [Formatos numéricos](#formatos-numéricos-d3-format)
* [Geografias](#geografias-d3-geo) ([Paths](#paths), [Projeções](#projeções), [Esférica matemática](#esférica-matemática), [Formas Esféricas](#formas-esféricas), [Streams](#streams), [Transformações](#transformações))
* [Hierarquias](#hierarquias-d3-hierarchy)
* [Interpoladores](#interpoladores-d3-interpolate)
* [Paths](#paths-d3-path)
* [Polígonos](#poligonos-d3-polygon)
* [Quadtrees](#quadtrees-d3-quadtree)
* [Números aleatórios](#números-aleatórios-d3-random)
* [Escalas](#escalas-d3-scale) ([Continuos](#escalas-contínuas), [Sequencial](#escalas-sequenciais), [Divergente](#escalas-divergentes), [Quantizar](#escalas-de-quantização), [Ordinais](#escalas-ordinais))
* [Seleções](#seleções-d3-selection) ([Selecionando](#selecionando-elements), [Modificando](#modificando-elements), [Data](#junção-de-dados), [Eventos](#manipulando-eventos), [Controle](#controle-de-fluxo), [Variáveis locais](#variáveis-locais), [Namespaces](#namespaces))
* [Formas](#formas-d3-shape) ([Arcos](#arcos), [Tortas](#tortas), [Linhas](#linhas), [Áreas](#áreas), [Curvas](#curvas), [Ligações](#ligações), [Símbolos](#símbolos), [Pilhas](#pilhas))
* [Formatos de hora](#formatos-de-hora-d3-time-format)
* [Intervalos de tempo](#intervalos-de-tempo-d3-time)
* [Temporizadores](#temporizadores-d3-timer)
* [Transições](#Transições-d3-transition)
* [Zoom](#zoom-d3-zoom)

D3 usa [versão semântica](http://semver.org/). A versão atual é exposta como d3.version.

## [Arrays (d3-array)](https://github.com/d3/d3-array/tree/v3.2.3)

Manipulação de matriz, ordenação, pesquisa, resumo, etc.
### [Estatística](https://github.com/d3/d3-array/blob/v3.2.3/README.md#statistics)

Métodos estatísticos básicas para calcular sumarizar .

* [d3.min](https://github.com/d3/d3-array/blob/v3.2.3/README.md#min) - calcula o valor mínimo em um iterável.
* [d3.minIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#minIndex) - calcula o índice do valor mínimo em um iterável.
* [d3.max](https://github.com/d3/d3-array/blob/v3.2.3/README.md#max) - calcula o valor máximo em um iterável.
* [d3.maxIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#maxIndex) - calcula o índice do valor máximo em um iterável.
* [d3.extent](https://github.com/d3/d3-array/blob/v3.2.3/README.md#extent) - calcula o valor mínimo e máximo em um iterável.
* [d3.sum](https://github.com/d3/d3-array/blob/v3.2.3/README.md#sum) - calcula a soma de uma iteração de números.
* [d3.mean](https://github.com/d3/d3-array/blob/v3.2.3/README.md#mean) - calcula a média aritmética de uma iteração de números.
* [d3.median](https://github.com/d3/d3-array/blob/v3.2.3/README.md#median) - calcula a mediana de um iterável de números (o quantil 0,5).
* [d3.medianIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#median) - calcula o índice mediano de um iterável de números (o quantil 0,5) .
* [d3.mode](https://github.com/d3/d3-array/blob/v3.2.3/README.md#mode) - calcula o modo (o valor mais comum) de um iterável de números.
* [d3.cumsum](https://github.com/d3/d3-array/blob/v3.2.3/README.md#cumsum) - calcula a soma cumulativa de um iterável.
* [d3.rank](https://github.com/d3/d3-array/blob/v3.2.3/README.md#rank) - calcula a ordem de classificação de um iterável.
* [d3.quantile](https://github.com/d3/d3-array/blob/v3.2.3/README.md#quantile) - calcula um quantil para uma iteração de números.
* [d3.quantileIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#quantileIndex) - calcula um quantil de índice para um iterável de números.
* [d3.quantileSorted](https://github.com/d3/d3-array/blob/v3.2.3/README.md#quantileSorted) - calcula um quantil para uma matriz classificada de números.
* [d3.variance](https://github.com/d3/d3-array/blob/v3.2.3/README.md#variance) - calcula a variância de uma iteração de números.
* [d3.deviation](https://github.com/d3/d3-array/blob/v3.2.3/README.md#deviation) - calcula o desvio padrão de uma iteração de números.
* [d3.fcumsum](https://github.com/d3/d3-array/blob/v3.2.3/README.md#fcumsum) - calcula uma soma cumulativa de números com precisão total.
* [d3.fsum](https://github.com/d3/d3-array/blob/v3.2.3/README.md#fsum) - calcula uma soma de precisão completa de um iterável de números.
* [novo d3.Adder](https://github.com/d3/d3-array/blob/v3.2.3/README.md#adder) - cria um somador de precisão total.
* [*adder*.add](https://github.com/d3/d3-array/blob/v3.2.3/README.md#adder_add) - adiciona um valor a um somador.
* [*adder*.valueOf](https://github.com/d3/d3-array/blob/v3.2.3/README.md#adder_valueOf) - retorna uma representação de precisão dupla do valor de um somador.
* [d3.blur](https://github.com/d3/d3-array/blob/v3.2.3/README.md#blur) - desfoca uma matriz de números no lugar.
* [d3.blur2](https://github.com/d3/d3-array/blob/v3.2.3/README.md#blur2) - desfoca uma matriz bidimensional de números no lugar.
* [d3.blurImage](https://github.com/d3/d3-array/blob/v3.2.3/README.md#blurImage) - desfoque um RGBA ImageData no local.
### [Busca](https://github.com/d3/d3-array/blob/v3.2.3/README.md#search)

Métodos para pesquisar arrays para um elemento específico.

* [d3.least](https://github.com/d3/d3-array/blob/v3.2.3/README.md#least) - retorna o menor elemento de um iterável.
* [d3.leastIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#leastIndex) - retorna o índice do menor elemento de um iterável.
* [d3.greatest](https://github.com/d3/d3-array/blob/v3.2.3/README.md#greatest) - retorna o maior elemento de um iterável.
* [d3.greatestIndex](https://github.com/d3/d3-array/blob/v3.2.3/README.md#greatestIndex) - retorna o índice do maior elemento de um iterável.
* [d3.bisectCenter](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisectCenter) - busca binária por um valor em uma matriz classificada.
* [d3.bisectLeft](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisectLeft) - pesquisa binária por um valor em uma matriz classificada.
* [d3.bisect](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisect) - pesquisa binária por um valor em uma matriz classificada.
* [d3.bisectRight](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisectRight) - pesquisa binária por um valor em uma matriz classificada.
* [d3.bisector](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisector) - divide ao meio usando um acessador ou comparador.
* [*bisector*.center](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisector_center) - busca binária por um valor em uma matriz classificada.
* [*bissector*.left](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisector_left) - bisectLeft, com o comparador fornecido.
* [*bissector*.right](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bisector_right) - bisectRight, com o comparador fornecido.
* [d3.quickselect](https://github.com/d3/d3-array/blob/v3.2.3/README.md#quickselect) - reordene uma matriz de números.
* [d3.ascending](https://github.com/d3/d3-array/blob/v3.2.3/README.md#ascending) - calcula a ordem natural de dois valores.
* [d3.descending](https://github.com/d3/d3-array/blob/v3.2.3/README.md#descending) - calcula a ordem natural de dois valores.

### [Transformações](https://github.com/d3/d3-array/blob/v3.2.3/README.md#transformations)

Métodos para transformar arrays e para gerar novos arrays.

* [d3.flatGroup](https://github.com/d3/d3-array/blob/v3.2.3/README.md#flatGroup) - agrupa um iterável em uma matriz plana.
* [d3.flatRollup](https://github.com/d3/d3-array/blob/v3.2.3/README.md#flatRollup) - reduz um iterável em uma matriz simples.
* [d3.group](https://github.com/d3/d3-array/blob/v3.2.3/README.md#group) - agrupa um iterável em um mapa aninhado.
* [d3.groups](https://github.com/d3/d3-array/blob/v3.2.3/README.md#groups) - agrupa um iterável em uma matriz aninhada.
* [d3.groupSort](https://github.com/d3/d3-array/blob/v3.2.3/README.md#groupSort) - classifica as chaves de acordo com os valores agrupados.
* [d3.index](https://github.com/d3/d3-array/blob/v3.2.3/README.md#index) - indexa um iterável em um mapa aninhado.
* [d3.indexes](https://github.com/d3/d3-array/blob/v3.2.3/README.md#indexes) - indexa um iterável em uma matriz aninhada.
* [d3.rollup](https://github.com/d3/d3-array/blob/v3.2.3/README.md#rollup) - reduz um iterável em um mapa aninhado.
* [d3.rollups](https://github.com/d3/d3-array/blob/v3.2.3/README.md#rollups) - reduz um iterável em uma matriz aninhada.
* [d3.count](https://github.com/d3/d3-array/blob/v3.2.3/README.md#count) - conta valores numéricos válidos em um iterável.
* [d3.cross](https://github.com/d3/d3-array/blob/v3.2.3/README.md#cross) - calcula o produto cartesiano de dois iteráveis.
* [d3.merge](https://github.com/d3/d3-array/blob/v3.2.3/README.md#merge) - mescla vários iteráveis em um array.
* [d3.pairs](https://github.com/d3/d3-array/blob/v3.2.3/README.md#pairs) - cria uma matriz de pares adjacentes de elementos.
* [d3.permute](https://github.com/d3/d3-array/blob/v3.2.3/README.md#permute) - reordene um iterável de elementos de acordo com um iterável de índices.
* [d3.shuffle](https://github.com/d3/d3-array/blob/v3.2.3/README.md#shuffle) - randomize a ordem de um iterável.
* [d3.shuffler](https://github.com/d3/d3-array/blob/v3.2.3/README.md#shuffler) - randomize a ordem de um iterável.
* [d3.ticks](https://github.com/d3/d3-array/blob/v3.2.3/README.md#ticks) - gera valores representativos a partir de um intervalo numérico.
* [d3.tickIncrement](https://github.com/d3/d3-array/blob/v3.2.3/README.md#tickIncrement) - gera valores representativos de um intervalo numérico.
* [d3.tickStep](https://github.com/d3/d3-array/blob/v3.2.3/README.md#tickStep) - gera valores representativos de um intervalo numérico.
* [d3.nice](https://github.com/d3/d3-array/blob/v3.2.3/README.md#nice) - estende um intervalo para alinhar com os ticks.
* [d3.range](https://github.com/d3/d3-array/blob/v3.2.3/README.md#range) - gera um intervalo de valores numéricos.
* [d3.transpose](https://github.com/d3/d3-array/blob/v3.2.3/README.md#transpose) - transpõe um array de arrays.
* [d3.zip](https://github.com/d3/d3-array/blob/v3.2.3/README.md#zip) - transpõe um número variável de arrays.

### [Iteráveis](https://github.com/d3/d3-array/blob/v3.2.3/README.md#iterables)

* [d3.every](https://github.com/d3/d3-array/blob/v3.2.3/README.md#every) - teste se todos os valores satisfazem uma condição.
* [d3.some](https://github.com/d3/d3-array/blob/v3.2.3/README.md#some) - teste se algum valor satisfaz uma condição.
* [d3.filter](https://github.com/d3/d3-array/blob/v3.2.3/README.md#filter) - valores de filtro.
* [d3.map](https://github.com/d3/d3-array/blob/v3.2.3/README.md#map) - valores do mapa.
* [d3.reduce](https://github.com/d3/d3-array/blob/v3.2.3/README.md#reduce) - reduz os valores.
* [d3.reverse](https://github.com/d3/d3-array/blob/v3.2.3/README.md#reverse) - inverte a ordem dos valores.
* [d3.sort](https://github.com/d3/d3-array/blob/v3.2.3/README.md#sort) - classifica valores.

### [Conjuntos](https://github.com/d3/d3-array/blob/v3.2.3/README.md#sets)

* [d3.difference](https://github.com/d3/d3-array/blob/v3.2.3/README.md#difference) - calcula uma diferença definida.
* [d3.disjoint](https://github.com/d3/d3-array/blob/v3.2.3/README.md#disjoint) - teste se dois conjuntos são disjuntos.
* [d3.intersection](https://github.com/d3/d3-array/blob/v3.2.3/README.md#intersection) - calcula uma interseção definida.
* [d3.superset](https://github.com/d3/d3-array/blob/v3.2.3/README.md#superset) - teste se um conjunto é um superconjunto de outro.
* [d3.subset](https://github.com/d3/d3-array/blob/v3.2.3/README.md#subset) - teste se um conjunto é um subconjunto de outro.
* [d3.union](https://github.com/d3/d3-array/blob/v3.2.3/README.md#union) - calcula uma união de conjuntos.

### [Histogramas](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bins)

Bin discrete samples into continuous, non-overlapping intervals.

* [d3.bin](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bin) - crie um novo gerador de bin.
* [*bin*](https://github.com/d3/d3-array/blob/v3.2.3/README.md#_bin) - agrupa uma determinada matriz de amostras.
* [*bin*.value](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bin_value) - especifique um acessador de valor para cada amostra.
* [*bin*.domain](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bin_domain) - especifique o intervalo de valores observáveis.
* [*bin*.thresholds](https://github.com/d3/d3-array/blob/v3.2.3/README.md#bin_thresholds) - especifique como os valores são divididos em compartimentos.
* [d3.thresholdFreedmanDiaconis](https://github.com/d3/d3-array/blob/v3.2.3/README.md#thresholdFreedmanDiaconis) - a regra de binning Freedman–Diaconis.
* [d3.thresholdScott](https://github.com/d3/d3-array/blob/v3.2.3/README.md#thresholdScott) - regra de binning de referência normal de Scott.
* [d3.thresholdSturges](https://github.com/d3/d3-array/blob/v3.2.3/README.md#thresholdSturges) - Fórmula de binning de Sturges.

### [Interando](https://github.com/d3/d3-array/blob/v3.2.3/README.md#interning)

* [d3.InternMap](https://github.com/d3/d3-array/blob/v3.2.3/README.md#InternMap) - um mapa de chave interna.
* [d3.InternSet](https://github.com/d3/d3-array/blob/v3.2.3/README.md#InternSet) - um conjunto interno de valor.

## [Eixos (d3-axis)](https://github.com/d3/d3-axis/tree/v3.0.0)

Marcas de referência legíveis por humanos para escalas.

* [d3.axisTop](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axisTop) - crie um novo gerador de eixo orientado para cima.
* [d3.axisRight](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axisRight) - crie um novo gerador de eixo orientado à direita.
* [d3.axisBottom](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axisBottom) - cria um novo gerador de eixo orientado para baixo.
* [d3.axisLeft](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axisLeft) - crie um novo gerador de eixo orientado à esquerda.
* [*axis*](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#_axis) - gera um eixo para a seleção dada.
* [*axis*.scale](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_scale) - defina a escala.
* [*axis*.ticks](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_ticks) - personalize como os ticks são gerados e formatados.
* [*axis*.tickArguments](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickArguments) - personalize como os ticks são gerados e formatados.
* [*axis*.tickValues](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickValues) - defina os valores do tick explicitamente.
* [*axis*.tickFormat](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickFormat) - defina o formato do tick explicitamente.
* [*axis*.tickSize](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickSize) - defina o tamanho dos ticks.
* [*axis*.tickSizeInner](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickSizeInner) - defina o tamanho dos ticks internos.
* [*axis*.tickSizeOuter](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickSizeOuter) - defina o tamanho dos ticks externos (extensão).
* [*axis*.tickPadding](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_tickPadding) - defina o preenchimento entre marcas e rótulos.
* [*axis*.offset](https://github.com/d3/d3-axis/blob/v3.0.0/README.md#axis_offset) - defina o deslocamento de pixel para bordas nítidas.

## [Brushes (d3-brush)](https://github.com/d3/d3-brush/tree/v3.0.0)

Selecione uma região uni ou bidimensional usando o mouse ou toque.

* [d3.brush](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush) - crie um novo pincel bidimensional.
* [d3.brushX](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brushX) - crie um pincel ao longo da dimensão *x*.
* [d3.brushY](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brushY) - crie um pincel ao longo da dimensão *y*.
* [*brush*](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#_brush) - aplique o pincel a uma seleção.
* [*brush*.move](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_move) - move a seleção do pincel.
* [*brush*.clear](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_clear) - limpa a seleção do pincel.
* [*brush*.extent](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_extent) - define a região que pode ser escovada.
* [*brush*.filter](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_filter) - controle quais eventos de entrada iniciam a escovação.
* [*brush*.touchable](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_touchable) - defina o detector de suporte de toque.
* [*brush*.keyModifiers](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_keyModifiers) - ativa ou desativa a interação de teclas.
* [*brush*.handleSize](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_handleSize) - defina o tamanho das alças do pincel.
* [*brush*.on](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brush_on) - escuta eventos de pincel.
* [d3.brushSelection](https://github.com/d3/d3-brush/blob/v3.0.0/README.md#brushSelection) - obtenha a seleção de pincel para um determinado nó.

## [Chords (d3-chord)](https://github.com/d3/d3-chord/tree/v3.0.1)

* [d3.chord](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chord) - crie um novo layout de acorde.
* [*chord*](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#_chord) - calcula o layout para a matriz fornecida.
* [*chord*.padAngle](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chord_padAngle) - defina o preenchimento entre grupos adjacentes.
* [*chord*.sortGroups](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chord_sortGroups) - define a ordem do grupo.
* [*chord*.sortSubgroups](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chord_sortSubgroups) - define a ordem de origem e destino dentro dos grupos.
* [*chord*.sortChords](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chord_sortChords) - defina a ordem dos acordes nos grupos.
* [d3.chordDirected](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chordDirected) - crie um gerador de acordes direcionados.
* [d3.chordTranspose](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#chordTranspose) - crie um gerador de acordes transpostos.
* [d3.ribbon](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon) - crie um gerador de forma de fita.
* [*ribbon*](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#_ribbon) - gera uma forma de fita.
* [*ribbon*.source](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_source) - defina o acessador de origem.
* [*ribbon*.target](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_target) - defina o acessador de destino.
* [*ribbon*.radius](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_radius) - defina a origem da fita e o raio de destino.
* [*ribbon*.sourceRadius](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_sourceRadius) - defina o raio de origem da fita.
* [*ribbon*.targetRadius](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_targetRadius) - defina o raio de destino da faixa de opções.
* [*ribbon*.startAngle](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_startAngle) - defina a origem da fita ou o ângulo inicial de destino.
* [*ribbon*.endAngle](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_endAngle) - defina a origem da fita ou o ângulo final de destino.
* [*ribbon*.padAngle](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_padAngle) - defina o acessador de ângulo do pad.
* [*ribbon*.context](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbon_context) - defina o contexto de renderização.
* [d3.ribbonArrow](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbonArrow) - crie um gerador de fita de seta.
* [*ribbonArrow*.headRadius](https://github.com/d3/d3-chord/blob/v3.0.1/README.md#ribbonArrow_headRadius) - defina o acessor do raio da ponta da seta.

## [Cores (d3-color)](https://github.com/d3/d3-color/tree/v3.1.0)

Manipulação de cores e conversão de espaços de cores.

* [d3.color](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color) - analisa o especificador de cor CSS fornecido.
* [*color*.opacity](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_opacity) - a opacidade da cor.
* [*color*.rgb](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_rgb) - calcule o equivalente RGB desta cor.
* [*color*.copy](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_copy) - retorna uma cópia desta cor.
* [*color*.brighter](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_brighter) - crie uma cópia mais brilhante desta cor.
* [*color*.darker](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_darker) - cria uma cópia mais escura desta cor.
* [*color*.displayable](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_displayable) - retorna verdadeiro se a cor puder ser exibida em hardware padrão.
* [*color*.formatHex](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_formatHex) - retorna a representação de string RRGBBB hexadecimal desta cor.
* [*color*.formatHex8](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_formatHex8) - retorna a representação de string hexadecimal RRGGBBAA desta cor.
* [*color*.formatHsl](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_formatHsl) - retorna a representação de string RGB desta cor.
* [*color*.formatRgb](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_formatRgb) - retorna a representação de string HSL desta cor.
* [*color*.toString](https://github.com/d3/d3-color/blob/v3.1.0/README.md#color_toString) - retorna a representação de string RGB desta cor.
* [d3.rgb](https://github.com/d3/d3-color/blob/v3.1.0/README.md#rgb) - cria uma nova cor RGB.
* [*rgb*.clamp](https://github.com/d3/d3-color/blob/v3.1.0/README.md#rgb_clamp) - retorna a cópia desta cor presa ao espaço de cores RGB.
* [d3.hsl](https://github.com/d3/d3-color/blob/v3.1.0/README.md#hsl) - crie uma nova cor HSL.
* [*hsl*.clamp](https://github.com/d3/d3-color/blob/v3.1.0/README.md#hsl_clamp) - retorna a cópia desta cor presa ao espaço de cores HSL.
* [d3.lab](https://github.com/d3/d3-color/blob/v3.1.0/README.md#lab) - crie uma nova cor Lab.
* [d3.gray](https://github.com/d3/d3-color/blob/v3.1.0/README.md#gray) - crie um novo Lab gray.
* [d3.hcl](https://github.com/d3/d3-color/blob/v3.1.0/README.md#hcl) - crie uma nova cor HCL.
* [d3.lch](https://github.com/d3/d3-color/blob/v3.1.0/README.md#lch) - cria uma nova cor HCL.
* [d3.cubehelix](https://github.com/d3/d3-color/blob/v3.1.0/README.md#cubehelix) - crie uma nova cor Cubehelix.

## [Esquema de cores (d3-scale-chromatic)](https://github.com/d3/d3-scale-chromatic/tree/v3.0.0)

Cores e paletas para escalas quantitativas, ordinais e categóricas.
### Categórico

* [d3.schemeCategory10](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeCategory10) - uma matriz de dez cores categóricas.
* [d3.schemeAccent](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeAccent) - uma matriz de oito cores categóricas.
* [d3.schemeDark2](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeDark2) - uma matriz de oito cores categóricas.
* [d3.schemePaired](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePaired) - uma matriz de doze cores categóricas.
* [d3.schemePastel1](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePastel1) - uma matriz de nove cores categóricas.
* [d3.schemePastel2](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePastel2) - uma matriz de oito cores categóricas.
* [d3.schemeSet1](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeSet1) - uma matriz de nove cores categóricas.
* [d3.schemeSet2](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeSet2) - uma matriz de oito cores categóricas.
* [d3.schemeSet3](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeSet3) - uma matriz de doze cores categóricas.
* [d3.schemeTableau10](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeTableau10) - uma matriz de dez cores categóricas.

### Divergente

* [d3.interpolateBrBG](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateBrBG) - interpolador ColorBrewer BrBG.
* [d3.interpolatePiYG](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePiYG) - interpolador ColorBrewer PiYG.
* [d3.interpolatePRGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePRGn) - interpolador ColorBrewer PRGn.
* [d3.interpolatePuOr](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePuOr) - interpolador ColorBrewer PuOr.
* [d3.interpolateRdBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRdBu) - interpolador ColorBrewer RdBu.
* [d3.interpolateRdGy](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRdGy) - interpolador ColorBrewer RdGy.
* [d3.interpolateRdYlBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRdYlBu) - interpolador ColorBrewer RdYlBu.
* [d3.interpolateRdYlGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRdYlGn) - interpolador ColorBrewer RdYlGn.
* [d3.interpolateSpectral](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateSpectral) - ColorBrewer interpolador espectral.
* [d3.schemeBrBG](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeBrBG) - Esquema ColorBrewer BrBG.
* [d3.schemePiYG](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePiYG) - Esquema ColorBrewer PiYG.
* [d3.schemePRGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePRGn) - Esquema ColorBrewer PRGn.
* [d3.schemePuOr](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePuOr) - Esquema ColorBrewer PuOr.
* [d3.schemeRdBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeRdBu) - Esquema ColorBrewer RdBu.
* [d3.schemeRdGy](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeRdGy) - Esquema ColorBrewer RdGy.
* [d3.schemeRdYlBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeRdYlBu) - Esquema ColorBrewer RdYlBu.
* [d3.schemeRdYlGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeRdYlGn) - Esquema ColorBrewer RdYlGn.
* [d3.schemeSpectral](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeSpectral) - Esquema espectral do ColorBrewer.

### Sequencial (Single Hue)

* [d3.interpolateBlues](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateBlues) -
* [d3.interpolateGreens](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateGreens) -
* [d3.interpolateGreys](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateGreys) -
* [d3.interpolateOranges](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateOranges) -
* [d3.interpolatePurples](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePurples) -
* [d3.interpolateReds](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateReds) -
* [d3.schemeBlues](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeBlues) -
* [d3.schemeGreens](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeGreens) -
* [d3.schemeGreys](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeGreys) -
* [d3.schemeOranges](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeOranges) -
* [d3.schemePurples](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePurples) -
* [d3.schemeReds](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeReds) -

### Sequencial (Multi-Hue)

* [d3.interpolateBuGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateBuGn) - interpolador ColorBrewer BuGn.
* [d3.interpolateBuPu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateBuPu) - interpolador ColorBrewer BuPu.
* [d3.interpolateCividis](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateCividis) - interpolador cividis.
* [d3.interpolateCool](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateCool) - interpolador legal.
* [d3.interpolateCubehelixDefault](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateCubehelixDefault) - interpolador cubehelix.
* [d3.interpolateGnBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateGnBu) - interpolador ColorBrewer GnBu.
* [d3.interpolateInferno](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateInferno) - interpolador inferno.
* [d3.interpolateMagma](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateMagma) - interpolador de magma.
* [d3.interpolateOrRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateOrRd) - interpolador ColorBrewer OrRd.
* [d3.interpolatePlasma](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePlasma) - interpolador de plasma.
* [d3.interpolatePuBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePuBu) - interpolador ColorBrewer PuBu.
* [d3.interpolatePuBuGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePuBuGn) - interpolador ColorBrewer PuBuGn.
* [d3.interpolatePuRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolatePuRd) - interpolador ColorBrewer PuRd.
* [d3.interpolateRdPu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRdPu) - interpolador ColorBrewer RdPu.
* [d3.interpolateTurbo](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateTurbo) - interpolador turbo.
* [d3.interpolateViridis](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateViridis) - interpolador viridis.
* [d3.interpolateWarm](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateWarm) - interpolador quente.
* [d3.interpolateYlGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateYlGn) - interpolador ColorBrewer YlGn.
* [d3.interpolateYlGnBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateYlGnBu) - interpolador ColorBrewer YlGnBu.
* [d3.interpolateYlOrBr](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateYlOrBr) - interpolador ColorBrewer YlOrBr.
* [d3.interpolateYlOrRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateYlOrRd) - interpolador ColorBrewer YlOrRd.
* [d3.schemeBuGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeBuGn) - Esquema ColorBrewer BuGn.
* [d3.schemeBuPu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeBuPu) - Esquema ColorBrewer BuPu.
* [d3.schemeGnBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeGnBu) - Esquema ColorBrewer GnBu.
* [d3.schemeOrRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeOrRd) - Esquema ColorBrewer OrRd.
* [d3.schemePuBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePuBu) - Esquema ColorBrewer PuBu.
* [d3.schemePuBuGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePuBuGn) - Esquema ColorBrewer PuBuGn.
* [d3.schemePuRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemePuRd) - Esquema ColorBrewer PuRd.
* [d3.schemeRdPu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeRdPu) - Esquema ColorBrewer RdPu.
* [d3.schemeYlGn](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeYlGn) - Esquema ColorBrewer YlGn.
* [d3.schemeYlGnBu](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeYlGnBu) - Esquema ColorBrewer YlGnBu.
* [d3.schemeYlOrBr](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeYlOrBr) - Esquema ColorBrewer YlOrBr.
* [d3.schemeYlOrRd](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#schemeYlOrRd) - Esquema ColorBrewer YlOrRd.
### Cíclico

* [d3.interpolateRainbow](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateRainbow) - o arco-íris “menos zangado”
* [d3.interpolateSinebow](https://github.com/d3/d3-scale-chromatic/blob/v3.0.0/README.md#interpolateSinebow) - o arco-íris suave “sinebow”

## [Contornos (d3-contour)](https://github.com/d3/d3-contour/tree/v4.0.2)

Calcular polígonos de contorno usando quadrados em movimento.

* [d3.contours](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contours) - crie um novo gerador de contorno.
* [*contours*](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#_contours) - calcula os contornos para uma determinada grade de valores.
* [*contours*.contour](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contours_contour) - calcula um contorno para um determinado valor.
* [*contours*.size](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contours_size) - defina o tamanho de um gerador de contorno.
* [*contours*.smooth](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contours_smooth) - define se os contornos gerados são suavizados ou não.
* [*contours*.thresholds](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contours_thresholds) - define os limites de um gerador de contorno.
* [d3.contourDensity](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#contourDensity) - crie um novo estimador de densidade.
* [*density*](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#_density) - estima a densidade de uma determinada matriz de amostras.
* [*density*.x](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_x) - defina o acessador *x* do estimador de densidade.
* [*density*.y](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_y) - defina o acessador *y* do estimador de densidade.
* [*density*.weight](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_weight) - defina o acessador *weight* do estimador de densidade.
* [*density*.size](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_size) - defina o tamanho do estimador de densidade.
* [*density*.cellSize](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_cellSize) - defina o tamanho da célula do estimador de densidade.
* [*density*.thresholds](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_thresholds) - defina os limites do estimador de densidade.
* [*density*.bandwidth](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_bandwidth) - defina a largura de banda do estimador de densidade.
* [*density*.contours](https://github.com/d3/d3-contour/blob/v4.0.2/README.md#density_contours) - calcula contornos de densidade.

## [Diagrama Voronoi (d3-delaunay)](https://github.com/d3/d3-delaunay/tree/v6.0.4)

Calcule o diagrama de Voronoi de um conjunto de pontos bidimensionais.

* [new Delaunay](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#new_Delaunay) - cria uma triangulação delaunay para uma matriz de coordenadas de ponto.
* [Delaunay.from](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_from) - cria uma triangulação delaunay para um iterável de pontos.
* [*delaunay*.points](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_points) - as coordenadas dos pontos.
* [*delaunay*.halfedges](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_halfedges) - as meias-bordas delaunay.
* [*delaunay*.hull](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_hull) - o casco convexo como índices de pontos.
* [*delaunay*.triangles](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_triangles) - os triângulos delaunay.
* [*delaunay*.inedges](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_inedges) - as bordas delaunay
* [*delaunay*.find](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_find) - encontre o ponto mais próximo na triangulação delaunay.
* [*delaunay*.neighbors](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_neighbors) - os vizinhos de um ponto na triangulação delaunay.
* [*delaunay*.render](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_render) - renderiza as arestas da triangulação delaunay.
* [*delaunay*.renderHull](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_renderHull) - renderiza o casco convexo.
* [*delaunay*.renderTriangle](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_renderTriangle) - renderiza um triângulo.
* [*delaunay*.renderPoints](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_renderPoints) - renderiza os pontos.
* [*delaunay*.hullPolygon](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_hullPolygon) - o casco convexo fechado como coordenadas de ponto.
* [*delaunay*.trianglePolygons](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_trianglePolygons) - iterar sobre todos os triângulos como polígonos.
* [*delaunay*.trianglePolygon](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_trianglePolygon) - retorna um triângulo como um polígono.
* [*delaunay*.update](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_update) - atualize uma triangulação delaunay no local.
* [*delaunay*.voronoi](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#delaunay_voronoi) - calcula o diagrama voronoi associado a uma triangulação delaunay.
* [*voronoi*.delaunay](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_delaunay) - a triangulação delaunay da fonte do diagrama de voronoi.
* [*voronoi*.circumcenters](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_circumcenters) - os circuncentros dos triângulos.
* [*voronoi*.vectors](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_vectors) - instruções para as células externas (infinitas) do diagrama voronoi.
* [*voronoi*.xmin](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_xmin) - defina o limite *xmin* da extensão.
* [*voronoi*.ymin](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_ymin) - defina o limite *ymin* da extensão.
* [*voronoi*.xmax](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_xmax) - defina o limite *xmax* da extensão.
* [*voronoi*.ymax](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_ymax) - defina o limite *ymax* da extensão.
* [*voronoi*.contains](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_contains) - teste se um ponto está dentro de uma célula voronoi.
* [*voronoi*.neighbors](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_neighbors) - os vizinhos de um ponto no diagrama de voronoi.
* [*voronoi*.render](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_render) - renderiza a malha de células voronoi.
* [*voronoi*.renderBounds](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_renderBounds) - renderiza a extensão.
* [*voronoi*.renderCell](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_renderCell) - renderiza uma célula voronoi.
* [*voronoi*.cellPolygons](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_cellPolygons) - iterar sobre todas as células como polígonos.
* [*voronoi*.cellPolygon](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_cellPolygon) - retorna uma célula como um polígono.
* [*voronoi*.update](https://github.com/d3/d3-delaunay/blob/v6.0.4/README.md#voronoi_update) - atualize um diagrama voronoi no local.

## [Despachos (d3-dispatch)](https://github.com/d3/d3-dispatch/tree/v3.0.1)

Separe preocupações usando retornos de chamada nomeados.

* [d3.dispatch](https://github.com/d3/d3-dispatch/blob/v3.0.1/README.md#dispatch) - crie um despachante de evento personalizado.
* [*dispatch*.on](https://github.com/d3/d3-dispatch/blob/v3.0.1/README.md#dispatch_on) - registrar ou cancelar o registro de um ouvinte de evento.
* [*dispatch*.copy](https://github.com/d3/d3-dispatch/blob/v3.0.1/README.md#dispatch_copy) - cria uma cópia de um dispatcher.
* [*dispatch*.call](https://github.com/d3/d3-dispatch/blob/v3.0.1/README.md#dispatch_call) - despacha um evento para ouvintes registrados.
* [*dispatch*.apply](https://github.com/d3/d3-dispatch/blob/v3.0.1/README.md#dispatch_apply) - despacha um evento para ouvintes registrados.

## [Dragging (d3-drag)](https://github.com/d3/d3-drag/tree/v3.0.0)

Arraste e solte SVG, HTML ou Canvas usando o mouse ou entrada de toque.

* [d3.drag](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag) - cria um comportamento de arrastar.
* [*drag*](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#_drag) - aplica o comportamento de arrastar a uma seleção.
* [*drag*.container](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_container) - defina o sistema de coordenadas.
* [*drag*.filter](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_filter) - ignore alguns eventos de entrada iniciais.
* [*drag*.touchable](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_touchable) - defina o detector de suporte de toque.
* [*drag*.subject](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_subject) - define o que está sendo arrastado.
* [*drag*.clickDistance](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_clickDistance) - defina o limite de distância do clique.
* [*drag*.on](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#drag_on) - ouça eventos de arrastar.
* [d3.dragDisable](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#dragDisable) - evita arrastar e soltar nativo e seleção de texto.
* [d3.dragEnable](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#dragEnable) - permite arrastar e soltar nativo e seleção de texto.
* [*event*.on](https://github.com/d3/d3-drag/blob/v3.0.0/README.md#event_on) - ouça eventos de arrastar no gesto atual.

## [Valores separados por delimitador (d3-dsv)](https://github.com/d3/d3-dsv/tree/v3.0.1)

Analisar e formatar valores separados por delimitador, mais comumente CSV e TSV.

* [d3.csvParse](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvParse) - analisa a string CSV fornecida, retornando uma matriz de objetos.
* [d3.csvParseRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvParseRows) - analisa a string CSV fornecida, retornando uma matriz de linhas.
* [d3.csvFormat](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvFormat) - formata a matriz de objetos fornecida como CSV.
* [d3.csvFormatBody](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvFormatBody) - formata a matriz de objetos fornecida como CSV.
* [d3.csvFormatRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvFormatRows) - formata a matriz de linhas fornecida como CSV.
* [d3.csvFormatRow](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvFormatRow) - formata a linha fornecida como CSV.
* [d3.csvFormatValue](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#csvFormatValue) - formata o valor fornecido como CSV.
* [d3.tsvParse](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvParse) - analisa a string TSV fornecida, retornando uma matriz de objetos.
* [d3.tsvParseRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvParseRows) - analisa a string TSV fornecida, retornando uma matriz de linhas.
* [d3.tsvFormat](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvFormat) - formata a matriz de objetos fornecida como TSV.
* [d3.tsvFormatBody](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvFormatBody) - formata a matriz de objetos fornecida como TSV.
* [d3.tsvFormatRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvFormatRows) - formata a matriz de linhas fornecida como TSV.
* [d3.tsvFormatRow](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvFormatRow) - formata a linha fornecida como TSV.
* [d3.tsvFormatValue](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#tsvFormatValue) - formata o valor fornecido como TSV.
* [d3.dsvFormat](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsvFormat) - cria um novo analisador e formatador para o delimitador fornecido.
* [*dsv*.parse](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_parse) - analisa a string fornecida, retornando uma matriz de objetos.
* [*dsv*.parseRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_parseRows) - analisa a string fornecida, retornando uma matriz de linhas.
* [*dsv*.format](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_format) - formata a matriz de objetos fornecida.
* [*dsv*.formatBody](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_formatBody) - formata a matriz de objetos fornecida.
* [*dsv*.formatRows](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_formatRows) - formata a matriz de linhas fornecida.
* [*dsv*.formatRow](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_formatRow) - formata a linha fornecida.
* [*dsv*.formatValue](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#dsv_formatValue) - formata o valor fornecido.
* [d3.autoType](https://github.com/d3/d3-dsv/blob/v3.0.1/README.md#autoType) - infere automaticamente tipos de valor para o objeto fornecido.
  
## [Easings (d3-ease)](https://github.com/d3/d3-ease/tree/v3.0.1)

Easing funções para animação suave.

* [*ease*](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#_ease) - facilita o tempo normalizado fornecido.
* [d3.easeLinear](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeLinear) - atenuação linear; a função identidade.
* [d3.easePolyIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easePolyIn) - atenuação polinomial; eleva o tempo à potência dada.
* [d3.easePolyOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easePolyOut) - atenuação polinomial reversa.
* [d3.easePoly](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easePoly) - um alias para easyPolyInOut.
* [d3.easePolyInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easePolyInOut) - atenuação polinomial simétrica.
* [*poly*.exponent](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#poly_exponent) - especifique o expoente polinomial.
* [d3.easeQuadIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeQuadIn) - atenuação quadrática; tempo de quadrados.
* [d3.easeQuadOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeQuadOut) - easing quadrático reverso.
* [d3.easeQuad](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeQuad) - um alias paraeasyQuadInOut.
* [d3.easeQuadInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeQuadInOut) - atenuação quadrática simétrica.
* [d3.easeCubicIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCubicIn) - atenuação cúbica; tempo de cubos.
* [d3.easeCubicOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCubicOut) - atenuação cúbica reversa.
* [d3.easeCubic](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCubic) - um alias paraeasyCubicInOut.
* [d3.easeCubicInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCubicInOut) - atenuação cúbica simétrica.
* [d3.easeSinIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeSinIn) - atenuação senoidal.
* [d3.easeSinOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeSinOut) - easing senoidal reverso.
* [d3.easeSin](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeSin) - um apelido para easySinInOut.
* [d3.easeSinInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeSinInOut) - atenuação senoidal simétrica.
* [d3.easeExpIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeExpIn) - atenuação exponencial.
* [d3.easeExpOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeExpOut) - atenuação exponencial reversa.
* [d3.easeExp](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeExp) - um alias para easyExpInOut.
* [d3.easeExpInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeExpInOut) - atenuação exponencial simétrica.
* [d3.easeCircleIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCircleIn) - atenuação circular.
* [d3.easeCircleOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCircleOut) - easing circular reverso.
* [d3.easeCircle](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCircle) - um alias paraeasyCircleInOut.
* [d3.easeCircleInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeCircleInOut) - atenuação circular simétrica.
* [d3.easeElasticIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeElasticIn) - flexibilização elástica, como um elástico.
* [d3.easeElastic](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeElastic) - um alias para easeElasticOut.
* [d3.easeElasticOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeElasticOut) - easing elástico reverso.
* [d3.easeElasticInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeElasticInOut) - atenuação elástica simétrica.
* [*elastic*.amplitude](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#elastic_amplitude) - especifique a amplitude elástica.
* [*elastic*.period](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#elastic_period) - especifique o período elástico.
* [d3.easeBackIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBackIn) - easing antecipatório, como um dançarino dobrando os joelhos antes de pular.
* [d3.easeBackOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBackOut) - easing antecipatório reverso.
* [d3.easeBack](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBack) - um alias para easyBackInOut.
* [d3.easeBackInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBackInOut) - easing antecipatório simétrico.
* [*back*.overshoot](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#back_overshoot) - especifique a quantidade de overshoot.
* [d3.easeBounceIn](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBounceIn) - bounce easing, como uma bola de borracha.
* [d3.easeBounce](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBounce) - um alias paraeasyBounceOut.
* [d3.easeBounceOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBounceOut) - suavização de rejeição reversa.
* [d3.easeBounceInOut](https://github.com/d3/d3-ease/blob/v3.0.1/README.md#easeBounceInOut) - atenuação de salto simétrico.

## [Fetches (d3-fetch)](https://github.com/d3/d3-fetch/tree/v3.0.1)

Métodos de conveniência no topo da API Fetch.

* [d3.blob](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#blob) - obtenha um arquivo como um blob.
* [d3.buffer](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#buffer) - obtém um arquivo como um buffer de matriz.
* [d3.csv](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#csv) - obtenha um arquivo de valores separados por vírgula (CSV).
* [d3.dsv](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#dsv) - obtenha um arquivo de valores separados por delimitador (CSV).
* [d3.html](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#html) - obtenha um arquivo HTML.
* [d3.image](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#image) - obtenha uma imagem.
* [d3.json](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#json) - obtenha um arquivo JSON.
* [d3.svg](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#svg) - obtenha um arquivo SVG.
* [d3.text](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#text) - obtenha um arquivo de texto simples.
* [d3.tsv](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#tsv) - obtenha um arquivo de valores separados por tabulações (TSV).
* [d3.xml](https://github.com/d3/d3-fetch/blob/v3.0.1/README.md#xml) - obtenha um arquivo XML.

## [Forças (d3-force)](https://github.com/d3/d3-force/tree/v3.0.0)

Layout de gráfico direcionado por força usando a integração Verlet de velocidade.

* [d3.forceSimulation](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceSimulation) - crie uma nova simulação de força.
* [*simulation*.restart](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_restart) - reaqueça e reinicie o cronômetro da simulação.
* [*simulation*.stop](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_stop) - pare o cronômetro da simulação.
* [*simulação*.tick](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_tick) - avance a simulação um passo.
* [*simulação*.nodes](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_nodes) - defina os nós da simulação.
* [*simulação*.alpha](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_alpha) - defina o alfa atual.
* [*simulation*.alphaMin](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_alphaMin) - defina o limite alfa mínimo.
* [*simulation*.alphaDecay](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_alphaDecay) - defina a taxa de decaimento exponencial alfa.
* [*simulation*.alphaTarget](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_alphaTarget) - defina o alfa alvo.
* [*simulation*.velocityDecay](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_velocityDecay) - defina a taxa de decaimento da velocidade.
* [*simulation*.force](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_force) - adicionar ou remover um force.
* [*simulation*.find](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_find) - encontre o nó mais próximo da posição especificada.
* [*simulation*.randomSource](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_randomSource) - defina a fonte aleatória da simulação.
* [*simulation*.on](https://github.com/d3/d3-force/blob/v3.0.0/README.md#simulation_on) - adicionar ou remover um ouvinte de evento.
* [*force*](https://github.com/d3/d3-force/blob/v3.0.0/README.md#_force) - aplique a força.
* [*force*.initialize](https://github.com/d3/d3-force/blob/v3.0.0/README.md#force_initialize) - inicialize a força com os nós fornecidos.
* [d3.forceCenter](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceCenter) - cria uma força centralizadora.
* [*center*.x](https://github.com/d3/d3-force/blob/v3.0.0/README.md#center_x) - defina a coordenada *x* do centro.
* [*center*.y](https://github.com/d3/d3-force/blob/v3.0.0/README.md#center_y) - defina a coordenada *y* do centro.
* [*center*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#center_strength) - defina a intensidade da força de centralização.
* [d3.forceCollide](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceCollide) - cria uma força de colisão circular.
* [*collide*.radius](https://github.com/d3/d3-force/blob/v3.0.0/README.md#collide_radius) - defina o raio do círculo.
* [*collide*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#collide_strength) - defina a intensidade da resolução de colisão.
* [*collide*.iterations](https://github.com/d3/d3-force/blob/v3.0.0/README.md#collide_iterations) - defina o número de iterações.
* [d3.forceLink](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceLink) - cria uma força de link.
* [*link*.links](https://github.com/d3/d3-force/blob/v3.0.0/README.md#link_links) - defina a matriz de links.
* [*link*.id](https://github.com/d3/d3-force/blob/v3.0.0/README.md#link_id) - vincula nós por índice numérico ou identificador de string.
* [*link*.distance](https://github.com/d3/d3-force/blob/v3.0.0/README.md#link_distance) - defina a distância do link.
* [*link*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#link_strength) - defina a força do link.
* [*link*.iterations](https://github.com/d3/d3-force/blob/v3.0.0/README.md#link_iterations) - defina o número de iterações.
* [d3.forceManyBody](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceManyBody) - crie uma força de muitos corpos.
* [*manyBody*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#manyBody_strength) - defina a intensidade da força.
* [*manyBody*.theta](https://github.com/d3/d3-force/blob/v3.0.0/README.md#manyBody_theta) - define a precisão da aproximação Barnes–Hut.
* [*manyBody*.distanceMin](https://github.com/d3/d3-force/blob/v3.0.0/README.md#manyBody_distanceMin) - limita a força quando os nós estão próximos.
* [*manyBody*.distanceMax](https://github.com/d3/d3-force/blob/v3.0.0/README.md#manyBody_distanceMax) - limita a força quando os nós estão distantes.
* [d3.forceX](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceX) - crie uma força de posicionamento *x*.
* [*x*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#x_strength) - defina a intensidade da força.
* [*x*.x](https://github.com/d3/d3-force/blob/v3.0.0/README.md#x_x) - defina a coordenada *x* de destino.
* [d3.forceY](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceY) - crie uma força de posicionamento *y*.
* [*y*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#y_strength) - defina a intensidade da força.
* [*y*.y](https://github.com/d3/d3-force/blob/v3.0.0/README.md#y_y) - defina a coordenada *y* de destino.
* [d3.forceRadial](https://github.com/d3/d3-force/blob/v3.0.0/README.md#forceRadial) - cria uma força de posicionamento radial.
* [*radial*.strength](https://github.com/d3/d3-force/blob/v3.0.0/README.md#radial_strength) - defina a intensidade da força.
* [*radial*.radius](https://github.com/d3/d3-force/blob/v3.0.0/README.md#radial_radius) - defina o raio alvo.
* [*radial*.x](https://github.com/d3/d3-force/blob/v3.0.0/README.md#radial_x) - defina a coordenada *x* do centro do alvo.
* [*radial*.y](https://github.com/d3/d3-force/blob/v3.0.0/README.md#radial_y) - defina a coordenada *y* do centro do alvo.

## [Formatos numéricos (d3-format)](https://github.com/d3/d3-format/tree/v3.1.0)

Formatar números para consumo humano.

* [d3.format](https://github.com/d3/d3-format/blob/v3.1.0/README.md#format) - alias para *locale*.format na localidade padrão.
* [d3.formatPrefix](https://github.com/d3/d3-format/blob/v3.1.0/README.md#formatPrefix) - alias para *locale*.formatPrefix na localidade padrão.
* [*locale*.format](https://github.com/d3/d3-format/blob/v3.1.0/README.md#locale_format) - cria um formato numérico.
* [*locale*.formatPrefix](https://github.com/d3/d3-format/blob/v3.1.0/README.md#locale_formatPrefix) - cria um formato de número de prefixo SI.
* [d3.formatSpecifier](https://github.com/d3/d3-format/blob/v3.1.0/README.md#formatSpecifier) - analisa um especificador de formato numérico.
* [novo d3.FormatSpecifier](https://github.com/d3/d3-format/blob/v3.1.0/README.md#FormatSpecifier) - aumenta um objeto especificador de formato numérico.
* [d3.precisionFixed](https://github.com/d3/d3-format/blob/v3.1.0/README.md#precisionFixed) - calcula precisão decimal para notação de ponto fixo.
* [d3.precisionPrefix](https://github.com/d3/d3-format/blob/v3.1.0/README.md#precisionPrefix) - calcula a precisão decimal para notação de prefixo SI.
* [d3.precisionRound](https://github.com/d3/d3-format/blob/v3.1.0/README.md#precisionRound) - calcula dígitos significativos para notação arredondada.
* [d3.formatLocale](https://github.com/d3/d3-format/blob/v3.1.0/README.md#formatLocale) - defina uma localidade personalizada.
* [d3.formatDefaultLocale](https://github.com/d3/d3-format/blob/v3.1.0/README.md#formatDefaultLocale) - define a localidade padrão.

### [Geografias (d3-geo)](https://github.com/d3/d3-geo/tree/v3.1.0)

Projeções geográficas, formas e matemática.
### [Paths](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#paths)

* [d3.geoPath](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoPath) - crie um novo gerador de caminho geográfico.
* [*path*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_path) - projeta e renderiza o recurso especificado.
* [*path*.area](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_area) - calcula a área planar projetada de um determinado recurso.
* [*path*.bounds](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_bounds) - calcula a caixa delimitadora planar projetada de um determinado recurso.
* [*path*.centroid](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_centroid) - calcula o centróide planar projetado de um determinado recurso.
* [*path*.measure](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_measure) - calcula o comprimento planar projetado de um determinado recurso.
* [*path*.projection](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_projection) - defina a projeção geográfica.
* [*path*.context](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_context) - defina o contexto de renderização.
* [*path*.digits](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_digits) - defina a precisão de saída.
* [*path*.pointRadius](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#path_pointRadius) - defina o raio para exibir recursos de ponto.

### [Projeções](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projections)

* [*projection*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_projection) - projeta o ponto especificado da esfera para o plano.
* [*projection*.invert](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_invert) - desprojeta o ponto especificado do plano para a esfera.
* [*projection*.stream](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_stream) - envolve o fluxo especificado na geometria do projeto.
* [*projection*.preclip](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_preclip) - defina a função de recorte esférico da projeção.
* [*projection*.postclip](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_postclip) - defina a função de recorte cartesiano da projeção.
* [*projection*.clipAngle](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_clipAngle) - defina o raio do círculo do clipe.
* [*projection*.clipExtent](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_clipExtent) - defina a extensão do clipe da viewport, em pixels.

* [*projection*.scale](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_scale) - defina o fator de escala.
* [*projection*.translate](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_translate) - defina o deslocamento da tradução.
* [*projection*.center](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_center) - defina o ponto central.
* [*projection*.angle](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_angle) - defina a rotação pós-projeção.
* [*projection*.reflectX](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_reflectX) - reflete a dimensão *x*.
* [*projection*.reflectY](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_reflectY) - reflete a dimensão *y*.
* [*projection*.rotate](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_rotate) - defina os ângulos de rotação esférica de três eixos.
* [*projection*.precision](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_precision) - defina o limite de precisão para amostragem adaptativa.
* [*projection*.fitExtent](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_fitExtent) - defina a escala e traduza para caber em um objeto GeoJSON.
* [*projection*.fitSize](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_fitSize) - defina a escala e traduza para caber em um objeto GeoJSON.
* [*projection*.fitWidth](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_fitWidth) - defina a escala e traduza para ajustar um objeto GeoJSON.
* [*projection*.fitHeight](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#projection_fitHeight) - defina a escala e traduza para caber em um objeto GeoJSON.
* [d3.geoAzimuthalEqualArea](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAzimuthalEqualArea) - a projeção azimutal de área igual.
* [d3.geoAzimuthalEqualAreaRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAzimuthalEqualAreaRaw) - a projeção de área igual azimutal bruta.
* [d3.geoAzimuthalEquidistant](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAzimuthalEquidistant) - a projeção equidistante azimutal.
* [d3.geoAzimuthalEquidistantRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAzimuthalEquidistantRaw) - a projeção equidistante azimutal bruta.
* [d3.geoGnomonic](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoGnomonic) - a projeção gnomônica.
* [d3.geoGnomonicRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoGnomonicRaw) - a projeção gnomônica bruta.
* [d3.geoOrthographic](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoOrthographic) - a projeção ortográfica azimutal.
* [d3.geoOrthographicRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoOrthographicRaw) - a projeção ortográfica azimutal bruta.
* [d3.geoStereographic](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoStereographic) - a projeção estereográfica azimutal.
* [d3.geoStereographicRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoStereographicRaw) - a projeção estereográfica azimutal bruta.
* [d3.geoEqualEarth](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoEqualEarth) - a projeção Equal Earth.
* [d3.geoEqualEarthRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoEqualEarthRaw) - a projeção Equal Earth bruta.
* [d3.geoAlbersUsa](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAlbersUsa) - uma projeção composta de Albers para os Estados Unidos.
* [*conic*.parallels](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#conic_parallels) - defina os dois paralelos padrão.
* [d3.geoAlbers](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoAlbers) - a projeção cônica de área igual de Albers.
* [d3.geoConicConformal](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicConformal) - a projeção conforme cônica.
* [d3.geoConicConformalRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicConformalRaw) - a projeção conformal cônica bruta.
* [d3.geoConicEqualArea](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicEqualArea) - a projeção cônica de área igual (Albers).
* [d3.geoConicEqualAreaRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicEqualAreaRaw) - a projeção de área igual cônica bruta (Albers).
* [d3.geoConicEquidistant](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicEquidistant) - a projeção cônica equidistante.
* [d3.geoConicEquidistantRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoConicEquidistantRaw) - a projeção equidistante cônica bruta.
* [d3.geoEquirectangular](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoEquirectangular) - a projeção equirectangular (plate carreé).
* [d3.geoEquirectangularRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoEquirectangularRaw) - a projeção equirectangular bruta (plate carreé).
* [d3.geoMercator](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoMercator) - a projeção esférica de Mercator.
* [d3.geoMercatorRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoMercatorRaw) - a projeção bruta de Mercator.
* [d3.geoTransverseMercator](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoTransverseMercator) - a projeção esférica transversal de Mercator.
* [d3.geoTransverseMercatorRaw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoTransverseMercatorRaw) - a projeção esférica transversa bruta de Mercator.
* [d3.geoNaturalEarth1](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoNaturalEarth1) - a projeção Equal Earth, versão 1.
* [d3.geoNaturalEarth1Raw](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoNaturalEarth1Raw) - a projeção bruta Equal Earth, versão 1

### [Projeções brutas](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#raw-projections)

* [*project*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_project) - projeta o ponto especificado da esfera para o plano.
* [*project*.invert](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#project_invert) - desprojeta o ponto especificado do plano para a esfera.
* [d3.geoProjection](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoProjection) - crie uma projeção personalizada.
* [d3.geoProjectionMutator](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoProjectionMutator) - crie uma projeção configurável personalizada.
### [Esférica matemática](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#spherical-math)

* [d3.geoArea](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoArea) - calcula a área esférica de um determinado recurso.
* [d3.geoBounds](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoBounds) - calcula a caixa delimitadora de latitude-longitude para um determinado recurso.
* [d3.geoCentroid](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoCentroid) - calcula o centróide esférico de um determinado recurso.
* [d3.geoDistance](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoDistance) - calcula a distância do grande arco entre dois pontos.
* [d3.geoLength](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoLength) - calcula o comprimento de uma string de linha ou o perímetro de um polígono.
* [d3.geoInterpolate](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoInterpolate) - interpolar entre dois pontos ao longo de um grande arco.
* [d3.geoContains](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoContains) - teste se um ponto está dentro de um determinado recurso.
* [d3.geoRotation](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoRotation) - cria uma função de rotação para os ângulos especificados.
* [*rotation*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_rotation) - gire o ponto dado ao redor da esfera.
* [*rotation*.invert](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#rotation_invert) - desgirar o ponto dado ao redor da esfera.
### [Formas Esféricas](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#spherical-shapes)

* [d3.geoCircle](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoCircle) - crie um gerador de círculos.
* [*círculo*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_circle) - gera um círculo por partes como um polígono.
* [*circle*.center](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#circle_center) - especifique o centro do círculo em latitude e longitude.
* [*circle*.radius](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#circle_radius) - especifique o raio angular em graus.
* [*circle*.precision](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#circle_precision) - especifique a precisão do círculo por partes.
* [d3.geoGraticule](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoGraticule) - crie um gerador de gratícula.
* [*graticule*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#_graticule) - gera uma MultiLineString de meridianos e paralelos.
* [*graticule*.lines](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_lines) - gera uma matriz de LineStrings de meridianos e paralelos.
* [*graticule*.outline](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_outline) - gera um Polígono da extensão da gratícula.
* [*graticule*.extent](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_extent) - obter ou definir as extensões principais e secundárias.
* [*graticule*.extentMajor](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_extentMajor) - obtenha ou defina a extensão principal.
* [*graticule*.extentMinor](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_extentMinor) - obtenha ou defina a extensão menor.
* [*graticule*.step](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_step) - obter ou definir os intervalos de passo maior e menor.
* [*graticule*.stepMajor](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_stepMajor) - obtenha ou defina os principais intervalos de passos.
* [*graticule*.stepMinor](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_stepMinor) - obtenha ou defina os intervalos de passo menores.
* [*graticule*.precision](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#graticule_precision) - obtenha ou defina a precisão latitudinal.
* [d3.geoGraticule10](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoGraticule10) - gera a gratícula global padrão de 10°.

### [Streams](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#streams)

* [d3.geoStream](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoStream) - converte um objeto GeoJSON em um fluxo de geometria.
* [*stream*.point](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_point) - indica um ponto com as coordenadas especificadas.
* [*stream*.lineStart](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_lineStart) - indica o início de uma linha ou anel.
* [*stream*.lineEnd](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_lineEnd) - indica o fim de uma linha ou anel.
* [*stream*.polygonStart](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_polygonStart) - indica o início de um polígono.
* [*stream*.polygonEnd](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_polygonEnd) - indica o fim de um polígono.
* [*stream*.sphere](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#stream_sphere) - indica a esfera.

### [Transformações](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#transforms)

* [d3.geoTransform](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoTransform) - defina uma transformação de geometria personalizada.
* [d3.geoIdentity](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoIdentity) - dimensionar, traduzir ou recortar geometria planar.

### [Recorte](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#clipping)

* [*preclip*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#preclip) - pré-clipping em coordenadas geográficas.
* [*postclip*](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#postclip) - pós-clipping em coordenadas planares.
* [d3.geoClipAntimeridian](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoClipAntimeridian) - corta geometrias esféricas que cruzam o antimeridiano.
* [d3.geoClipCircle](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoClipCircle) - recorta geometrias esféricas em um pequeno círculo.
* [d3.geoClipRectangle](https://github.com/d3/d3-geo/blob/v3.1.0/README.md#geoClipRectangle) - recorta geometrias planas em uma viewport retangular.
## [Hierarquias (d3-hierarchy)](https://github.com/d3/d3-hierarchy/tree/v3.1.2)

Algoritmos de layout para visualização de dados hierárquicos.

* [d3.hierarchy](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#hierarchy) - constrói um nó raiz a partir de dados hierárquicos.
* [*node*.ancestors](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_ancestors) - gera uma matriz de ancestrais.
* [*node*.descendants](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_descendants) - gera uma matriz de descendentes.
* [*node*.leaves](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_leaves) - gera um array de folhas.
* [*node*.find](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_find) - encontre um nó na hierarquia.
* [*node*.path](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_path) - gera o caminho mais curto para outro nó.
* [*node*.links](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_links) - gera uma matriz de links.
* [*node*.sum](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_sum) - avalia e agrega valores quantitativos.
* [*node*.count](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_count) - conte o número de folhas.
* [*node*.sort](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_sort) - classifica todos os irmãos descendentes.
* [*node*[Symbol.iterator]](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_iterator) - iterar em uma hierarquia.
* [*node*.each](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_each) - travessia em largura.
* [*node*.eachAfter](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_eachAfter) - travessia pós-ordem.
* [*node*.eachBefore](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_eachBefore) - travessia de pré-encomenda.
* [*node*.copy](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#node_copy) - copia uma hierarquia.
* [d3.stratify](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#stratify) - cria um novo operador stratify.
* [*stratify*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_stratify) - construa um nó raiz a partir de dados tabulares.
* [*stratify*.id](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#stratify_id) - defina o acessador de id do nó.
* [*stratify*.parentId](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#stratify_parentId) - defina o acessador de id do nó pai.
* [*stratify*.path](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#stratify_path) - defina o acessador de caminho.
* [d3.cluster](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#cluster) - crie um novo layout de cluster (dendrograma).
* [*cluster*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_cluster) - layout da hierarquia especificada em um dendrograma.
* [*cluster*.size](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#cluster_size) - defina o tamanho do layout.
* [*cluster*.nodeSize](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#cluster_nodeSize) - defina o tamanho do nó.
* [*cluster*.separation](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#cluster_separation) - define a separação entre as folhas.
* [d3.tree](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#tree) - crie um novo layout de árvore organizada.
* [*tree*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_tree) - layout da hierarquia especificada em uma árvore organizada.
* [*tree*.size](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#tree_size) - defina o tamanho do layout.
* [*tree*.nodeSize](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#tree_nodeSize) - defina o tamanho do nó.
* [*tree*.separation](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#tree_separation) - defina a separação entre os nós.
* [d3.treemap](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap) - crie um novo layout de mapa de árvore.
* [*treemap*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_treemap) - layout da hierarquia especificada como um mapa de árvore.
* [*treemap*.tile](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_tile) - defina o método de mosaico.
* [*treemap*.size](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_size) - defina o tamanho do layout.
* [*treemap*.round](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_round) - define se as coordenadas de saída são arredondadas.
* [*treemap*.padding](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_padding) - defina o preenchimento.
* [*treemap*.paddingInner](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingInner) - defina o preenchimento entre irmãos.
* [*treemap*.paddingOuter](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingOuter) - defina o preenchimento entre pai e filhos.
* [*treemap*.paddingTop](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingTop) - defina o preenchimento entre a borda superior do pai e os filhos.
* [*treemap*.paddingRight](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingRight) - defina o preenchimento entre a borda direita do pai e os filhos.
* [*treemap*.paddingBottom](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingBottom) - defina o preenchimento entre a borda inferior do pai e os filhos.
* [*treemap*.paddingLeft](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemap_paddingLeft) - defina o preenchimento entre a borda esquerda do pai e os filhos.
* [d3.treemapBinary](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapBinary) - lado a lado usando uma árvore binária balanceada.
* [d3.treemapDice](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapDice) - lado a lado em uma linha horizontal.
* [d3.treemapSlice](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapSlice) - lado a lado em uma coluna vertical.
* [d3.treemapSliceDice](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapSliceDice) - alterne entre cortar e cortar.
* [d3.treemapSquarify](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapSquarify) - lado a lado usando linhas quadradas por Bruls *et. al.*
* [d3.treemapResquarify](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#treemapResquarify) - como d3.treemapSquarify, mas executa atualizações estáveis.
* [*squarify*.ratio](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#squarify_ratio) - defina a proporção do retângulo desejado.
* [d3.partition](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#partition) - crie um novo layout de partição (pingente de gelo ou sunburst).
* [*partition*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_partition) - layout da hierarquia especificada como um diagrama de partição.
* [*partition*.size](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#partition_size) - defina o tamanho do layout.
* [*partition*.round](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#partition_round) - define se as coordenadas de saída são arredondadas.
* [*partition*.padding](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#partition_padding) - defina o preenchimento.
* [d3.pack](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#pack) - crie um novo layout de empacotamento circular.
* [*pack*](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#_pack) - faça o layout da hierarquia especificada usando o empacotamento circular.
* [*pack*.radius](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#pack_radius) - defina o acessor radius.
* [*pack*.size](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#pack_size) - defina o tamanho do layout.
* [*pack*.padding](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#pack_padding) - defina o preenchimento.
* [d3.packSiblings](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#packSiblings) - empacota a matriz especificada de círculos.
* [d3.packEnclose](https://github.com/d3/d3-hierarchy/blob/v3.1.2/README.md#packEnclose) - coloque a matriz especificada de círculos.
  
## [Interpoladores (d3-interpolate)](https://github.com/d3/d3-interpolate/tree/v3.0.1)

Interpole números, cores, strings, arrays, objetos, o que for!

* [d3.interpolate](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolate) - interpola valores arbitrários.
* [d3.interpolateNumber](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateNumber) - interpolar números.
* [d3.interpolateRound](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateRound) - interpolar inteiros.
* [d3.interpolateString](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateString) - interpola strings com números embutidos.
* [d3.interpolateDate](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateDate) - interpolar datas.
* [d3.interpolateArray](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateArray) - interpola matrizes de valores arbitrários.
* [d3.interpolateNumberArray](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateNumberArray) - interpola matrizes de números.
* [d3.interpolateObject](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateObject) - interpolar objetos arbitrários.
* [d3.interpolateTransformCss](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateTransformCss) - interpola transformações CSS 2D.
* [d3.interpolateTransformSvg](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateTransformSvg) - interpola transformações 2D SVG.
* [d3.interpolateZoom](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateZoom) - zoom e panorâmica entre duas visualizações.
* [*interpolateZoom*.rho](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolate_rho) - defina a curvatura *rho* do interpolador de zoom.
* [d3.interpolateDiscrete](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateDiscrete) - gera um interpolador discreto a partir de um conjunto de valores.
* [d3.quantize](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#quantize) - gera amostras com espaçamento uniforme a partir de um interpolador.
* [d3.interpolateRgb](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateRgb) - interpolar cores RGB.
* [d3.interpolateRgbBasis](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateRgbBasis) - gera um B-spline através de um conjunto de cores.
* [d3.interpolateRgbBasisClosed](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateRgbBasisClosed) - gera um B-spline fechado por meio de um conjunto de cores.
* [d3.interpolateHsl](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateHsl) - interpolar cores HSL.
* [d3.interpolateHslLong](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateHslLong) - interpolar cores HSL, o caminho mais longo.
* [d3.interpolateLab](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateLab) - interpola as cores do Lab.
* [d3.interpolateHcl](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateHcl) - interpolar cores HCL.
* [d3.interpolateHclLong](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateHclLong) - interpolar cores HCL, o caminho mais longo.
* [d3.interpolateCubehelix](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateCubehelix) - interpolar cores Cubehelix.
* [d3.interpolateCubehelixLong](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateCubehelixLong) - interpolar cores Cubehelix, o caminho mais longo.
* [*interpolate*.gamma](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolate_gamma) - aplique correção de gama durante a interpolação.
* [d3.interpolateHue](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateHue) - interpola um ângulo de tonalidade.
* [d3.interpolateBasis](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateBasis) - gera um B-spline por meio de um conjunto de valores.
* [d3.interpolateBasisClosed](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#interpolateBasisClosed) - gera um B-spline fechado por meio de um conjunto de valores.
* [d3.piecewise](https://github.com/d3/d3-interpolate/blob/v3.0.1/README.md#piecewise) - gera um interpolador linear por partes a partir de um conjunto de valores.

## [Paths (d3-path)](https://github.com/d3/d3-path/tree/v3.1.0)

Serialize comandos de caminho do Canvas para SVG.

* [d3.path](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path) - crie um novo serializador de caminho.
* [*path*.moveTo](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_moveTo) - move para o ponto especificado.
* [*path*.closePath](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_closePath) - fecha o subcaminho atual.
* [*path*.lineTo](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_lineTo) - desenha um segmento de linha reta.
* [*path*.quadraticCurveTo](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_quadraticCurveTo) - desenha um segmento Bézier quadrático.
* [*path*.bezierCurveTo](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_bezierCurveTo) - desenha um segmento cúbico de Bézier.
* [*path*.arcTo](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_arcTo) - desenha um segmento de arco circular.
* [*path*.arc](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_arc) - desenha um segmento de arco circular.
* [*path*.rect](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_rect) - desenha um retângulo.
* [*path*.digits](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_digits) - defina a precisão de saída.
* [*path*.toString](https://github.com/d3/d3-path/blob/v3.1.0/README.md#path_toString) - serializar para uma string de dados de caminho SVG.

## [Poligonos (d3-polygon)](https://github.com/d3/d3-polygon/tree/v3.0.1)

Operações geométricas para polígonos bidimensionais.

* [d3.polygonArea](https://github.com/d3/d3-polygon/blob/v3.0.1/README.md#polygonArea) - calcula a área do polígono fornecido.
* [d3.polygonCentroid](https://github.com/d3/d3-polygon/blob/v3.0.1/README.md#polygonCentroid) - calcula o centróide do polígono fornecido.
* [d3.polygonHull](https://github.com/d3/d3-polygon/blob/v3.0.1/README.md#polygonHull) - calcula a cobertura convexa dos pontos dados.
* [d3.polygonContains](https://github.com/d3/d3-polygon/blob/v3.0.1/README.md#polygonContains) - testa se um ponto está dentro de um polígono.
* [d3.polygonLength](https://github.com/d3/d3-polygon/blob/v3.0.1/README.md#polygonLength) - calcula o comprimento do perímetro do polígono fornecido.

## [Quadtrees (d3-quadtree)](https://github.com/d3/d3-quadtree/tree/v3.0.1)

Subdivisão espacial recursiva bidimensional.

* [d3.quadtree](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree) - cria uma nova quadtree vazia.
* [*quadtree*.x](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_x) - defina o acessador *x*.
* [*quadtree*.y](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_y) - defina o acessador *y*.
* [*quadtree*.extent](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_extent) - estenda a quadtree para cobrir uma extensão.
* [*quadtree*.cover](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_cover) - estenda a quadtree para cobrir um ponto.
* [*quadtree*.add](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_add) - adiciona um dado a uma quadtree.
* [*quadtree*.addAll](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_addAll) - adiciona uma matriz de dados a uma quadtree.
* [*quadtree*.remove](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_remove) - remove um dado de uma quadtree.
* [*quadtree*.removeAll](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_removeAll) - remove uma matriz de dados de uma quadtree.
* [*quadtree*.copy](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_copy) - cria uma cópia de um quadtree.
* [*quadtree*.root](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_root) - obtenha o nó raiz do quadtree.
* [*quadtree*.data](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_data) - recupera todos os dados do quadtree.
* [*quadtree*.size](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_size) - conte o número de dados na quadtree.
* [*quadtree*.find](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_find) - encontre rapidamente o datum mais próximo em uma quadtree.
* [*quadtree*.visit](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_visit) - visita seletivamente nós em uma quadtree.
* [*quadtree*.visitAfter](https://github.com/d3/d3-quadtree/blob/v3.0.1/README.md#quadtree_visitAfter) - visite todos os nós em uma quadtree.

## [Números aleatórios (d3-random)](https://github.com/d3/d3-random/tree/v3.0.1)

Gere números aleatórios de várias distribuições.

* [d3.randomUniform](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomUniform) - de uma distribuição uniforme.
* [d3.randomInt](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomInt) - de uma distribuição inteira uniforme.
* [d3.randomNormal](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomNormal) - de uma distribuição normal.
* [d3.randomLogNormal](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomLogNormal) - de uma distribuição log-normal.
* [d3.randomBates](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomBates) - de uma distribuição Bates.
* [d3.randomIrwinHall](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomIrwinHall) - de uma distribuição Irwin–Hall.
* [d3.randomExponential](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomExponential) - de uma distribuição exponencial.
* [d3.randomPareto](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomPareto) - de uma distribuição de Pareto.
* [d3.randomBernoulli](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomBernoulli) - de uma distribuição de Bernoulli.
* [d3.randomGeometric](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomGeometric) - de uma distribuição geométrica.
* [d3.randomBinomial](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomBinomial) - de uma distribuição binomial.
* [d3.randomGamma](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomGamma) - de uma distribuição gama.
* [d3.randomBeta](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomBeta) - de uma distribuição beta.
* [d3.randomWeibull](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomWeibull) - de uma distribuição Weibull, Gumbel ou Fréchet.
* [d3.randomCauchy](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomCauchy) - de uma distribuição Cauchy.
* [d3.randomLogistic](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomLogistic) - de uma distribuição logística.
* [d3.randomPoisson](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomPoisson) - de uma distribuição de Poisson.
* [*random*.source](https://github.com/d3/d3-random/blob/v3.0.1/README.md#random_source) - defina a fonte de aleatoriedade.
* [d3.randomLcg](https://github.com/d3/d3-random/blob/v3.0.1/README.md#randomLcg) - um gerador de números pseudoaleatórios semeados.

## [Escalas (d3-scale)](https://github.com/d3/d3-scale/tree/v4.0.2)

Codificações que mapeiam dados abstratos para representação visual.
### [Escalas Contínuas](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous-scales)

Mapeie um domínio quantitativo contínuo para um intervalo contínuo.

* [*contínuo*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_continuous) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*continuous*.invert](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_invert) - calcula o valor do domínio correspondente a um determinado valor de intervalo.
* [*continuous*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_domain) - defina o domínio de entrada.
* [*continuous*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_range) - defina o intervalo de saída.
* [*continuous*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*contínuo*.clamp](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_clamp) - habilita a fixação ao domínio ou intervalo.
* [*continuous*.unknown](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_unknown) - defina o valor de saída para entradas desconhecidas.
* [*continuous*.interpolate](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_interpolate) - defina o interpolador de saída.
* [*continuous*.ticks](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_ticks) - calcula valores representativos do domínio.
* [*contínuo*.tickFormat](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_tickFormat) - formata ticks para consumo humano.
* [*contínuo*.nice](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_nice) - estenda o domínio para bons números redondos.
* [*continuous*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#continuous_copy) - crie uma cópia desta escala.
* [d3.tickFormat](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#tickFormat) - formata ticks para consumo humano.
* [d3.scaleLinear](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleLinear) - cria uma escala linear quantitativa.
* [d3.scalePow](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scalePow) - crie uma escala de potência quantitativa.
* [*pow*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_pow) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*pow*.invert](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_invert) - calcula o valor do domínio correspondente a um determinado valor de intervalo.
* [*pow*.exponent](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_exponent) - defina o expoente de potência.
* [*pow*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_domain) - defina o domínio de entrada.
* [*pow*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_range) - defina o intervalo de saída.
* [*pow*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*pow*.clamp](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_clamp) - permite a fixação no domínio ou intervalo.
* [*pow*.interpolate](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_interpolate) - defina o interpolador de saída.
* [*pow*.ticks](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_ticks) - calcula valores representativos do domínio.
* [*pow*.tickFormat](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_tickFormat) - formata ticks para consumo humano.
* [*pow*.nice](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_nice) - estenda o domínio para bons números redondos.
* [*pow*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#pow_copy) - crie uma cópia desta escala.
* [d3.scaleSqrt](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSqrt) - crie uma escala de potência quantitativa com expoente 0,5.
* [d3.scaleLog](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleLog) - crie uma escala logarítmica quantitativa.
* [*log*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_log) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*log*.invert](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_invert) - calcula o valor do domínio correspondente a um determinado valor de intervalo.
* [*log*.base](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_base) - defina a base logarítmica.
* [*log*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_domain) - defina o domínio de entrada.
* [*log*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_range) - defina o intervalo de saída.
* [*log*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*log*.clamp](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_clamp) - habilita a fixação ao domínio ou intervalo.
* [*log*.interpolate](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_interpolate) - defina o interpolador de saída.
* [*log*.ticks](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_ticks) - calcula valores representativos do domínio.
* [*log*.tickFormat](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#log_tickFormat) - formata ticks para consumo humano.
* [*log*.nice](https://github.

### [Escalas sequenciais](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential-scales)

Mapeie um domínio quantitativo contínuo para um interpolador fixo contínuo.

* [d3.scaleSequential](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequential) - cria uma escala sequencial.
* [*sequential*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_sequential) - calcula o valor do intervalo correspondente a um valor de entrada.
* [*sequential*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_domain) - defina o domínio de entrada.
* [*sequential*.clamp](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_clamp) - ativa a fixação no domínio.
* [*sequential*.interpolator](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_interpolator) - defina o interpolador de saída da balança.
* [*sequential*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_range) - defina o intervalo de saída.
* [*sequential*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*sequential*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequential_copy) - crie uma cópia desta escala.
* [d3.scaleSequentialLog](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequentialLog) - cria uma escala sequencial logarítmica.
* [d3.scaleSequentialPow](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequentialPow) - crie uma escala sequencial de potência.
* [d3.scaleSequentialSqrt](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequentialSqrt) - crie uma escala sequencial de potência com expoente 0,5.
* [d3.scaleSequentialSymlog](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequentialSymlog) - cria uma escala sequencial logarítmica simétrica.
* [d3.scaleSequentialQuantile](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleSequentialQuantile) - crie uma escala sequencial usando uma transformação *p*-quantil.
* [*sequentialQuantile*.quantiles](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#sequentialQuantile_quantiles) - retorna os quantis da escala.

### [Escalas Divergentes](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging-scales)

Mapeie um domínio quantitativo contínuo para um interpolador fixo contínuo.

* [d3.scaleDiverging](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleDiverging) - cria uma escala divergente.
* [*diverging*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_diverging) - calcula o valor do intervalo correspondente a um valor de entrada.
* [*diverging*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_domain) - defina o domínio de entrada.
* [*diverging*.clamp](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_clamp) - permite a fixação no domínio ou intervalo.
* [*diverging*.interpolator](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_interpolator) - defina o interpolador de saída da escala.
* [*diverging*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_range) - defina o intervalo de saída.
* [*diverging*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*diverging*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_copy) - crie uma cópia desta escala.
* [*diverging*.unknown](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#diverging_unknown) - defina o valor de saída para entradas desconhecidas.
* [d3.scaleDivergingLog](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleDivergingLog) - cria uma escala logarítmica divergente.
* [d3.scaleDivergingPow](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleDivergingPow) - cria uma escala de potência divergente.
* [d3.scaleDivergingSqrt](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleDivergingSqrt) - crie uma escala de potência divergente com expoente 0,5.
* [d3.scaleDivergingSymlog](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleDivergingSymlog) - cria uma escala logarítmica simétrica divergente.

### [Escalas de quantização](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize-scales)

Mapeie um domínio quantitativo contínuo para um intervalo discreto.

* [d3.scaleQuantize](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleQuantize) - cria uma escala linear de quantização uniforme.
* [*quantize*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_quantize) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*quantize*.invertExtent](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_invertExtent) - calcula os valores de domínio correspondentes a um determinado valor de intervalo.
* [*quantize*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_domain) - defina o domínio de entrada.
* [*quantize*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_range) - defina o intervalo de saída.
* [*quantize*.ticks](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_ticks) - calcula valores representativos do domínio.
* [*quantize*.tickFormat](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_tickFormat) - formata ticks para consumo humano.
* [*quantize*.nice](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_nice) - estenda o domínio para bons números redondos.
* [*quantize*.thresholds](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_thresholds) - retorna a matriz de limites calculados dentro do domínio.
* [*quantize*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantize_copy) - crie uma cópia desta escala.
* [d3.scaleQuantile](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleQuantile) - cria uma escala linear de quantização quantílica.
* [*quantile*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_quantile) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*quantile*.invertExtent](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantile_invertExtent) - calcula os valores de domínio correspondentes a um determinado valor de intervalo.
* [*quantile*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantile_domain) - defina o domínio de entrada.
* [*quantile*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantile_range) - defina o intervalo de saída.
* [*quantile*.quantiles](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantile_quantiles) - obtenha os limites de quantil.
* [*quantile*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#quantile_copy) - crie uma cópia desta escala.
* [d3.scaleThreshold](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleThreshold) - cria uma escala linear de quantização arbitrária.
* [*threshold*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_threshold) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*threshold*.invertExtent](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#threshold_invertExtent) - calcula os valores de domínio correspondentes a um determinado valor de intervalo.
* [*threshold*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#threshold_domain) - defina o domínio de entrada.
* [*threshold*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#threshold_range) - defina o intervalo de saída.
* [*threshold*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#threshold_copy) - crie uma cópia desta escala.

### [Escalas Ordinais](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#ordinal-scales)

Mapeie um domínio discreto para um intervalo discreto.

* [d3.scaleOrdinal](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleOrdinal) - cria uma escala ordinal.
* [*ordinal*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_ordinal) - calcula o valor do intervalo correspondente a um determinado valor de domínio.
* [*ordinal*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#ordinal_domain) - defina o domínio de entrada.
* [*ordinal*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#ordinal_range) - defina o intervalo de saída.
* [*ordinal*.unknown](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#ordinal_unknown) - defina o valor de saída para entradas desconhecidas.
* [*ordinal*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#ordinal_copy) - crie uma cópia desta escala.
* [d3.scaleImplicit](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleImplicit) - um valor desconhecido especial para domínios implícitos.
* [d3.scaleBand](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scaleBand) - cria uma escala de banda ordinal.
* [*band*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_band) - calcula o início da banda correspondente a um determinado valor de domínio.
* [*band*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_domain) - defina o domínio de entrada.
* [*band*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_range) - defina o intervalo de saída.
* [*band*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*band*.round](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_round) - ativa o arredondamento.
* [*band*.paddingInner](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_paddingInner) - define o preenchimento entre as bandas.
* [*band*.paddingOuter](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_paddingOuter) - define o preenchimento fora da primeira e última bandas.
* [*band*.padding](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_padding) - define o preenchimento fora e entre as bandas.
* [*band*.align](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_align) - defina o alinhamento da banda, se houver espaço extra.
* [*band*.bandwidth](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_bandwidth) - obtém a largura de cada banda.
* [*band*.step](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_step) - obtenha a distância entre os inícios de bandas adjacentes.
* [*band*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#band_copy) - crie uma cópia desta escala.
* [d3.scalePoint](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#scalePoint) - cria uma escala de ponto ordinal.
* [*point*](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#_point) - calcula o ponto correspondente a um determinado valor de domínio.
* [*point*.domain](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_domain) - defina o domínio de entrada.
* [*point*.range](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_range) - defina o intervalo de saída.
* [*point*.rangeRound](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_rangeRound) - defina o intervalo de saída e ative o arredondamento.
* [*point*.round](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_round) - ativa o arredondamento.
* [*point*.padding](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_padding) - define o preenchimento fora do primeiro e do último ponto.
* [*point*.align](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_align) - defina o alinhamento do ponto, se houver espaço extra.
* [*point*.bandwidth](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_bandwidth) - retorna zero.
* [*point*.step](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_step) - obtém a distância entre o início de pontos adjacentes.
* [*point*.copy](https://github.com/d3/d3-scale/blob/v4.0.2/README.md#point_copy) - crie uma cópia desta escala.

## [Seleções (d3-selection)](https://github.com/d3/d3-selection/tree/v3.0.0)

Transforme o DOM selecionando elementos e juntando-se aos dados.
### [Selecionando Elementos](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selecting-elements)

* [d3.selection](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection) - select the root document element.
* [d3.select](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#select) - select an element from the document.
* [d3.selectAll](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selectAll) - select multiple elements from the document.
* [*selection*.select](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_select) - select a descendant element for each selected element.
* [*selection*.selectAll](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_selectAll) - select multiple descendants for each selected element.
* [*selection*.filter](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_filter) - filter elements based on data.
* [*selection*.merge](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_merge) - merge this selection with another.
* [*selection*.selectChild](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_selectChild) - select a child element for each selected element.
* [*selection*.selectChildren](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_selectChildren) - select the children elements for each selected element.
* [*selection*.selection](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_selection) - return the selection.
* [d3.matcher](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#matcher) - test whether an element matches a selector.
* [d3.selector](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selector) - select an element.
* [d3.selectorAll](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selectorAll) - select elements.
* [d3.window](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#window) - get a node’s owner window.
* [d3.style](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#style) - get a node’s current style value.

### [Modificando Elementos](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#modifying-elements)

* [*selection*.attr](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_attr) - obter ou definir um atributo.
* [*selection*.classed](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_classed) - obter, adicionar ou remover classes CSS.
* [*selection*.style](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_style) - obtenha ou defina uma propriedade de estilo.
* [*selection*.property](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_property) - obtenha ou defina uma propriedade (bruta).
* [*selection*.text](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_text) - obtenha ou defina o conteúdo do texto.
* [*selection*.html](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_html) - obtenha ou defina o HTML interno.
* [*selection*.append](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_append) - criar, anexar e selecionar novos elementos.
* [*selection*.insert](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_insert) - criar, inserir e selecionar novos elementos.
* [*selection*.remove](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_remove) - remove elementos do documento.
* [*selection*.clone](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_clone) - insere clones de elementos selecionados.
* [*selection*.sort](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_sort) - classifica os elementos no documento com base nos dados.
* [*selection*.order](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_order) - reordena elementos no documento para corresponder à seleção.
* [*selection*.raise](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_raise) - reordena cada elemento como o último filho de seu pai.
* [*selection*.lower](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_lower) - reordena cada elemento como o primeiro filho de seu pai.
* [d3.create](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#create) - cria e seleciona um elemento separado.
* [d3.creator](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#creator) - cria um elemento por nome.

### [Junção de Dados](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#joining-data)

* [*selection*.data](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_data) - bind elements to data.
* [*selection*.join](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_join) - enter, update or exit elements based on data.
* [*selection*.enter](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_enter) - get the enter selection (data missing elements).
* [*selection*.exit](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_exit) - get the exit selection (elements missing data).
* [*selection*.datum](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_datum) - get or set element data (without joining).

### [Manipulando Eventos](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#handling-events)

* [*selection*.on](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_on) - add or remove event listeners.
* [*selection*.dispatch](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_dispatch) - dispatch a custom event.
* [d3.pointer](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#pointer) - get the pointer’s position of an event.
* [d3.pointers](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#pointers) - get the pointers’ positions of an event.

### [Controle de fluxo](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#control-flow)

* [*selection*.each](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_each) - call a function for each element.
* [*selection*.call](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_call) - call a function with this selection.
* [*selection*.empty](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_empty) - returns true if this selection is empty.
* [*selection*.nodes](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_nodes) - returns an array of all selected elements.
* [*selection*.node](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_node) - returns the first (non-null) element.
* [*selection*.size](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_size) - returns the count of elements.
* [*selection*[Symbol.iterator]](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#selection_iterator) - iterate over the selection’s nodes.

### [Variáveis locais](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local-variables)

* [d3.local](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local) - declares a new local variable.
* [*local*.set](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local_set) - set a local variable’s value.
* [*local*.get](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local_get) - get a local variable’s value.
* [*local*.remove](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local_remove) - delete a local variable.
* [*local*.toString](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#local_toString) - get the property identifier of a local variable.

### [Namespaces](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#namespaces)

* [d3.namespace](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#namespace) - qualify a prefixed XML name, such as “xlink:href”.
* [d3.namespaces](https://github.com/d3/d3-selection/blob/v3.0.0/README.md#namespaces) - the built-in XML namespaces.

## [Formas (d3-shape)](https://github.com/d3/d3-shape/tree/v3.2.0)

Primitivas gráficas para visualização.

### [Arcos](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arcs)

Setores circulares ou anulares, como em um gráfico de pizza ou rosca.

* [d3.arc](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc) - crie um novo gerador de arco.
* [*arc*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_arc) - gera um arco para o datum fornecido.
* [*arc*.centroid](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_centroid) - calcula o ponto médio de um arco.
* [*arc*.innerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_innerRadius) - defina o raio interno.
* [*arc*.outerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_outerRadius) - defina o raio externo.
* [*arc*.cornerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_cornerRadius) - defina o raio do canto, para cantos arredondados.
* [*arc*.startAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_startAngle) - defina o ângulo inicial.
* [*arc*.endAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_endAngle) - defina o ângulo final.
* [*arc*.padAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_padAngle) - defina o ângulo entre arcos adjacentes, para arcos preenchidos.
* [*arc*.padRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_padRadius) - defina o raio no qual linearizar o preenchimento.
* [*arc*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_context) - defina o contexto de renderização.
* [*arc*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#arc_digits) - defina a precisão de saída.

### [Tortas](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pies)

Calcule os ângulos necessários para representar um conjunto de dados tabular como um gráfico de pizza ou rosca.

* [d3.pie](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie) - crie um novo gerador de pizza.
* [*pie*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_pie) - calcule os ângulos do arco para o conjunto de dados fornecido.
* [*pie*.value](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_value) - defina o acessador de valor.
* [*pie*.sort](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_sort) - defina o comparador de ordem de classificação.
* [*pie*.sortValues](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_sortValues) - defina o comparador de ordem de classificação.
* [*pie*.startAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_startAngle) - defina o ângulo inicial geral.
* [*pie*.endAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_endAngle) - defina o ângulo final geral.
* [*pie*.padAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pie_padAngle) - defina o ângulo do pad entre arcos adjacentes.

### [Linhas](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lines)

Uma spline ou polilinha, como em um gráfico de linha.

* [d3.line](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line) - crie um novo gerador de linha.
* [*line*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_line) - gera uma linha para o conjunto de dados fornecido.
* [*line*.x](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_x) - defina o acessador *x*.
* [*line*.y](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_y) - defina o acessador *y*.
* [*line*.defined](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_defined) - defina o acessador definido.
* [*line*.curve](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_curve) - defina o interpolador de curva.
* [*line*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_context) - defina o contexto de renderização.
* [*line*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#line_digits) - defina a precisão de saída.
* [d3.lineRadial](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial) - crie um novo gerador de linha radial.
* [*lineRadial*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_lineRadial) - gera uma linha para o conjunto de dados fornecido.
* [*lineRadial*.angle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_angle) - defina o acessador de ângulo.
* [*lineRadial*.radius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_radius) - defina o acessor radius.
* [*lineRadial*.defined](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_defined) - define o acessador definido.
* [*lineRadial*.curve](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_curve) - define o interpolador de curva.
* [*lineRadial*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_context) - defina o contexto de renderização.
* [*lineRadial*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#lineRadial_digits) - defina a precisão de saída.

### [Áreas](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areas)

Uma área, definida por uma linha superior e uma linha de base delimitadoras, como em um gráfico de área.

* [d3.area](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area) - crie um novo gerador de área.
* [*area*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_area) - gera uma área para o conjunto de dados fornecido.
* [*area*.x](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_x) - defina os acessadores *x0* e *x1*.
* [*area*.x0](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_x0) - defina o acessador *x* da linha de base.
* [*area*.x1](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_x1) - define o acessador *x* da linha superior.
* [*area*.y](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_y) - defina os acessadores *y0* e *y1*.
* [*area*.y0](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_y0) - defina o acessador *y* da linha de base.
* [*area*.y1](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_y1) - define o acessador *y* da linha superior.
* [*area*.defined](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_defined) - defina o acessador definido.
* [*area*.curve](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_curve) - defina o interpolador de curva.
* [*area*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_context) - defina o contexto de renderização.
* [*area*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_digits) - defina a precisão de saída.
* [*area*.lineX0](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_lineX0) - deriva uma linha para a borda esquerda de uma área.
* [*area*.lineY0](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_lineY0) - deriva uma linha para a borda superior de uma área.
* [*area*.lineX1](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_lineX1) - deriva uma linha para a borda direita de uma área.
* [*area*.lineY1](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#area_lineY1) - deriva uma linha para a borda inferior de uma área.
* [d3.areaRadial](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial) - crie um novo gerador de área radial.
* [*areaRadial*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_areaRadial) - gera uma área para o conjunto de dados fornecido.
* [*areaRadial*.angle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_angle) - defina os acessadores de ângulo inicial e final.
* [*areaRadial*.startAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_startAngle) - defina o acessador de ângulo inicial.
* [*areaRadial*.endAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_endAngle) - defina o acessador de ângulo final.
* [*areaRadial*.radius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_radius) - defina os acessadores de raio interno e externo.
* [*areaRadial*.innerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_innerRadius) - defina o acessador de raio interno.
* [*areaRadial*.outerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_outerRadius) - defina o acessador de raio externo.
* [*areaRadial*.defined](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_defined) - defina o acessador definido.
* [*areaRadial*.curve](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_curve) - define o interpolador de curva.
* [*areaRadial*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_context) - defina o contexto de renderização.
* [*areaRadial*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_digits) - defina a precisão de saída.
* [*areaRadial*.lineStartAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_lineStartAngle) - deriva uma linha para a borda inicial de uma área.
* [*areaRadial*.lineInnerRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_lineInnerRadius) - deriva uma linha para a borda interna de uma área.
* [*areaRadial*.lineEndAngle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_lineEndAngle) - deriva uma linha para a borda final de uma área.
* [*areaRadial*.lineOuterRadius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#areaRadial_lineOuterRadius) - deriva uma linha para a borda externa de uma área.

### [Curvas](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curves)

Interpolar entre pontos para produzir uma forma contínua.

* [d3.curveBasis](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBasis) - uma spline de base cúbica, repetindo os pontos finais.
* [d3.curveBasisClosed](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBasisClosed) - uma spline de base cúbica fechada.
* [d3.curveBasisOpen](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBasisOpen) - uma spline de base cúbica.
* [d3.curveBundle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBundle) - uma spline de base cúbica endireitada.
* [*bundle*.beta](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBundle_beta) - defina a tensão do pacote *beta*.
* [d3.curveBumpX](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBumpX) - uma spline Bézier cúbica com tangentes horizontais.
* [d3.curveBumpY](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveBumpY) - uma spline Bézier cúbica com tangentes verticais.
* [d3.curveCardinal](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCardinal) - uma spline cardinal cúbica, com diferença unilateral em cada extremidade.
* [d3.curveCardinalClosed](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCardinalClosed) - uma spline cardinal cúbica fechada.
* [d3.curveCardinalOpen](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCardinalOpen) - uma spline cardinal cúbica.
* [*cardinal*.tension](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCardinal_tension) - defina a tensão do spline cardinal.
* [d3.curveCatmullRom](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCatmullRom) - uma spline Catmull–Rom cúbica, com diferença unilateral em cada extremidade.
* [d3.curveCatmullRomClosed](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCatmullRomClosed) - uma spline Catmull–Rom cúbica fechada.
* [d3.curveCatmullRomOpen](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCatmullRomOpen) - uma spline Catmull–Rom cúbica.
* [*catmullRom*.alpha](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveCatmullRom_alpha) - defina o parâmetro Catmull–Rom *alpha*.
* [d3.curveLinear](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveLinear) - uma polilinha.
* [d3.curveLinearClosed](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveLinearClosed) - uma polilinha fechada.
* [d3.curveMonotoneX](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveMonotoneX) - uma spline cúbica que, dada a monotonicidade em *x*, a preserva em * y*.
* [d3.curveMonotoneY](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveMonotoneY) - uma spline cúbica que, dada a monotonicidade em *y*, a preserva em * x*.
* [d3.curveNatural](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveNatural) - uma spline cúbica natural.
* [d3.curveStep](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveStep) - uma função constante por partes.
* [d3.curveStepAfter](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveStepAfter) - uma função constante por partes.
* [d3.curveStepBefore](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curveStepBefore) - uma função constante por partes.
* [*curve*.areaStart](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curve_areaStart) - inicia um novo segmento de área.
* [*curve*.areaEnd](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curve_areaEnd) - finaliza o segmento de área atual.
* [*curve*.lineStart](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curve_lineStart) - inicia um novo segmento de linha.
* [*curve*.lineEnd](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curve_lineEnd) - finaliza o segmento de linha atual.
* [*curve*.point](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#curve_point) - adiciona um ponto ao segmento de linha atual.

### [Ligações](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#links)

Uma curva de Bézier cúbica suave de uma fonte para um alvo.

* [d3.link](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link) - crie um novo gerador de link.
* [d3.linkVertical](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#linkVertical) - crie um novo gerador de link vertical.
* [d3.linkHorizontal](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#linkHorizontal) - crie um novo gerador de link horizontal.
* [*link*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_link) - gerar um link.
* [*link*.source](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_source) - defina o acessador de origem.
* [*link*.target](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_target) - defina o acessador de destino.
* [*link*.x](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_x) - defina o ponto *x*-accessor.
* [*link*.y](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_y) - defina o ponto *y*-accessor.
* [*link*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_context) - defina o contexto de renderização.
* [*link*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#link_digits) - defina a precisão de saída.
* [d3.linkRadial](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#linkRadial) - crie um novo gerador de link radial.
* [*linkRadial*.angle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#linkRadial_angle) - define o acessador *angle* do ponto.
* [*linkRadial*.radius](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#linkRadial_radius) - define o acessador *radius* do ponto.

### [Símbolos](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbols)

Uma codificação de forma categórica, como em um gráfico de dispersão.

* [d3.symbol](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbol) - crie um novo gerador de símbolos.
* [*symbol*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_symbol) - gera um símbolo para o dado dado.
* [*symbol*.type](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbol_type) - defina o tipo de símbolo.
* [*symbol*.size](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbol_size) - defina o tamanho do símbolo em pixels quadrados.
* [*symbol*.context](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbol_context) - defina o contexto de renderização.
* [*symbol*.digits](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbol_digits) - defina a precisão de saída.
* [d3.symbolsFill](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolsFill) - uma matriz de tipos de símbolos integrados para preenchimento.
* [d3.symbolsStroke](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolsStroke) - uma matriz de tipos de símbolos integrados para traçado.
* [d3.symbolAsterisk](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolAsterisk) - um asterisco; para AVC.
* [d3.symbolCircle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolCircle) - um círculo; para preenchimento ou curso.
* [d3.symbolCross](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolCross) - uma cruz grega com braços de igual comprimento; Para preencher.
* [d3.symbolDiamond](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolDiamond) - um losango; Para preencher.
* [d3.symbolDiamond2](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolDiamond2) - um quadrado girado; para AVC.
* [d3.symbolPlus](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolPlus) - um sinal de mais; para AVC.
* [d3.symbolSquare](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolSquare) - um quadrado; Para preencher.
* [d3.symbolSquare2](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolSquare2) - um quadrado; para AVC.
* [d3.symbolStar](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolStar) - uma estrela pentagonal (pentagrama); Para preencher.
* [d3.symbolTriangle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolTriangle) - um triângulo apontando para cima; Para preencher.
* [d3.symbolTriangle2](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolTriangle2) - um triângulo apontando para cima; para AVC.
* [d3.symbolWye](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolWye) - uma forma de Y; Para preencher.
* [d3.symbolX](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolX) - uma forma de X; para AVC.
* [d3.pointRadial](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#pointRadial) - coordenadas relativas de um ponto dado um ângulo e raio.
* [*symbolType*.draw](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#symbolType_draw) - desenhe este símbolo para o contexto dado. 
### [Pilhas](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stacks)

Empilhe as formas, posicionando uma adjacente à outra, como em um gráfico de barras empilhadas.

* [d3.stack](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stack) - crie um novo gerador de pilha.
* [*stack*](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#_stack) - gera uma pilha para o conjunto de dados fornecido.
* [*stack*.keys](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stack_keys) - defina o acessador de chaves.
* [*stack*.value](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stack_value) - defina o acessador de valor.
* [*stack*.order](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stack_order) - defina o acessador do pedido.
* [*stack*.offset](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stack_offset) - defina o acessador de deslocamento.
* [d3.stackOrderAppearance](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderAppearance) - coloque a série mais antiga na parte inferior.
* [d3.stackOrderAscending](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderAscending) - coloque a menor série na parte inferior.
* [d3.stackOrderDescending](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderDescending) - coloque a maior série na parte inferior.
* [d3.stackOrderInsideOut](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderInsideOut) - coloque as séries anteriores no meio.
* [d3.stackOrderNone](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderNone) - use a ordem da série fornecida.
* [d3.stackOrderReverse](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOrderReverse) - use o reverso da ordem da série fornecida.
* [d3.stackOffsetExpand](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOffsetExpand) - normaliza a linha de base para zero e a linha superior para um.
* [d3.stackOffsetDiverging](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOffsetDiverging) - positivo acima de zero; negativo abaixo de zero.
* [d3.stackOffsetNone](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOffsetNone) - aplica uma linha de base zero.
* [d3.stackOffsetSilhouette](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOffsetSilhouette) - centraliza o streamgraph em torno de zero.
* [d3.stackOffsetWiggle](https://github.com/d3/d3-shape/blob/v3.2.0/README.md#stackOffsetWiggle) - minimiza a oscilação do streamgraph.

## [Formatos de Tempo (d3-time-format)](https://github.com/d3/d3-time-format/tree/v4.0.0)

Analisar e formatar horários, inspirados em strptime e strftime.

* [d3.timeFormat](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#timeFormat) - alias para *locale*.format na localidade padrão.
* [d3.timeParse](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#timeParse) - alias para *locale*.parse na localidade padrão.
* [d3.utcFormat](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#utcFormat) - alias para *locale*.utcFormat na localidade padrão.
* [d3.utcParse](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#utcParse) - alias para *locale*.utcParse na localidade padrão.
* [d3.isoFormat](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#isoFormat) - um formatador ISO 8601 UTC.
* [d3.isoParse](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#isoParse) - um analisador ISO 8601 UTC.
* [*locale*.format](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#locale_format) - cria um formatador de hora.
* [*locale*.parse](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#locale_parse) - cria um analisador de tempo.
* [*locale*.utcFormat](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#locale_utcFormat) - cria um formatador UTC.
* [*locale*.utcParse](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#locale_utcParse) - cria um analisador UTC.
* [d3.timeFormatLocale](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#timeFormatLocale) - defina uma localidade personalizada.
* [d3.timeFormatDefaultLocale](https://github.com/d3/d3-time-format/blob/v4.1.0/README.md#timeFormatDefaultLocale) - defina a localidade padrão.

## [Intervalos de Tempo (d3-time)](https://github.com/d3/d3-time/tree/v3.1.0)

Uma calculadora para as peculiares convenções de tempo da humanidade.

* [d3.timeInterval](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeInterval) - implemente um novo intervalo de tempo personalizado.
* [*interval*](https://github.com/d3/d3-time/blob/v3.1.0/README.md#_interval) - alias para *interval*.floor.
* [*interval*.floor](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_floor) - arredondar para o limite mais próximo.
* [*interval*.round](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_round) - arredonda para o limite mais próximo.
* [*interval*.ceil](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_ceil) - arredonda para o limite mais próximo.
* [*interval*.offset](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_offset) - compensa uma data em alguns intervalos.
* [*interval*.range](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_range) - gera um intervalo de datas nos limites do intervalo.
* [*interval*.filter](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_filter) - cria um subconjunto filtrado desse intervalo.
* [*interval*.every](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_every) - cria um subconjunto filtrado desse intervalo.
* [*interval*.count](https://github.com/d3/d3-time/blob/v3.1.0/README.md#interval_count) - limites de intervalo de contagem entre duas datas.
* [d3.timeMillisecond](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMillisecond), [d3.utcMillisecond](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMillisecond) - o intervalo de milissegundos.
* [d3.timeMilliseconds](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMilliseconds), [d3.utcMilliseconds](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMillisecond) - aliases para milisecond.range.
* [d3.timeSecond](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSecond), [d3.utcSecond](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSecond) - o segundo intervalo.
* [d3.timeSeconds](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSecond), [d3.utcSeconds](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSecond) - aliases para second.range.
* [d3.timeMinute](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMinute), [d3.utcMinute](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMinute) - o intervalo de minutos.
* [d3.timeMinutes](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMinute), [d3.utcMinutes](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMinute) - aliases para minute.range.
* [d3.timeHour](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeHour), [d3.utcHour](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeHour) - o intervalo de horas.
* [d3.timeHours](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeHour), [d3.utcHours](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeHour) - aliases para hour.range.
* [d3.timeDay](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeDay), [d3.utcDay](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeDay), [d3.unixDay](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeDay) - o intervalo do dia.
* [d3.timeDays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeDay), [d3.utcDays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeDay), [d3.unixDays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeDay) - aliases para day.range.
* [d3.timeWeek](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeWeek), [d3.utcWeek](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeWeek) - apelidos para domingo.
* [d3.timeWeeks](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeWeek), [d3.utcWeeks](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeWeek) - aliases para week.range.
* [d3.timeSunday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSunday), [d3.utcSunday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSunday) - o intervalo da semana, começando no domingo.
* [d3.timeSundays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSunday), [d3.utcSundays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSunday) - aliases para sunday.range.
* [d3.timeMonday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMonday), [d3.utcMonday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMonday) - o intervalo da semana, começando na segunda-feira.
* [d3.timeMondays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMonday), [d3.utcMondays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMonday) - aliases para monday.range.
* [d3.timeTuesday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeTuesday), [d3.utcTuesday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeTuesday) - o intervalo da semana, começando na terça-feira.
* [d3.timeTuesdays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeTuesday), [d3.utcTuesdays](https://github.com/d3/ d3-time/blob/v3.
* [d3.timeWednesday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeWednesday), [d3.utcWednesday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeWednesday) - o intervalo da semana, começando na quarta-feira.
* [d3.timeWednesdays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeWednesday), [d3.utcWednesdays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeWednesday) - aliases para quarta-feira.intervalo.
* [d3.timeThursday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeThursday), [d3.utcThursday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeThursday) - o intervalo da semana, começando na quinta-feira.
* [d3.timeThursdays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeThursday), [d3.utcThursdays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeThursday) - aliases para thursday.range.
* [d3.timeFriday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeFriday), [d3.utcFriday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeFriday) - o intervalo da semana, começando na sexta-feira.
* [d3.timeFridays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeFriday), [d3.utcFridays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeFriday) - aliases para friday.range.
* [d3.timeSaturday](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSaturday), [d3.utcSaturday](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSaturday) - o intervalo da semana, começando no sábado.
* [d3.timeSaturdays](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeSaturday), [d3.utcSaturdays](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeSaturday) - aliases para saburday.range.
* [d3.timeMonth](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMonth), [d3.utcMonth](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMonth) - o intervalo do mês.
* [d3.timeMonths](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeMonth), [d3.utcMonths](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeMonth) - aliases para months.range.
* [d3.timeYear](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeYear), [d3.utcYear](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeYear) - o intervalo de ano.
* [d3.timeYears](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeYear), [d3.utcYears](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#timeYear) - aliases para year.range.
* [d3.timeTicks](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeTicks), [d3.utcTicks](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#utcTicks) -
* [d3.timeTickInterval](https://github.com/d3/d3-time/blob/v3.1.0/README.md#timeTickInterval), [d3.utcTickInterval](https://github.com/d3/ d3-time/blob/v3.1.0/README.md#utcTickInterval) -
  
## [Temporizadores (d3-timer)](https://github.com/d3/d3-timer/tree/v3.0.1)

Uma fila eficiente para gerenciar milhares de animações simultâneas.

* [d3.now](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#now) - obtenha o tempo atual de alta resolução.
* [d3.timer](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#timer) - agende um novo cronômetro.
* [*timer*.restart](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#timer_restart) - redefina a hora de início do cronômetro e o retorno de chamada.
* [*timer*.stop](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#timer_stop) - pare o cronômetro.
* [d3.timerFlush](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#timerFlush) - execute imediatamente quaisquer temporizadores qualificados.
* [d3.timeout](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#timeout) - agende um cronômetro que pare em seu primeiro retorno de chamada.
* [d3.interval](https://github.com/d3/d3-timer/blob/v3.0.1/README.md#interval) - agende um timer que é chamado com um período configurável.

## [Transições (d3-transition)](https://github.com/d3/d3-transition/tree/v3.0.1)

Transições animadas para [seleções](#seleções).

* [*selection*.transition](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#selection_transition) - agende uma transição para os elementos selecionados.
* [*selection*.interrupt](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#selection_interrupt) - interrompe e cancela transições nos elementos selecionados.
* [d3.interrupt](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#interrupt) - interrompe a transição ativa para um determinado nó.
* [d3.transition](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition) - agende uma transição no elemento raiz do documento.
* [*transition*.select](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_select) - agende uma transição nos elementos selecionados.
* [*transition*.selectAll](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_selectAll) - agende uma transição nos elementos selecionados.
* [*transition*.selectChild](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_selectChild) - selecione um elemento filho para cada elemento selecionado.
* [*transition*.selectChildren](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_selectChildren) - selecione os elementos filhos para cada elemento selecionado.
* [*transition*.selection](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_selection) - retorna uma seleção para esta transição.
* [*transition*.filter](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_filter) - filtra elementos com base nos dados.
* [*transition*.merge](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_merge) - mescla esta transição com outra.
* [*transition*.transition](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_transition) - agende uma nova transição após esta.
* [d3.active](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#active) - selecione a transição ativa para um determinado nó.
* [*transition*.attr](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_attr) - entre o atributo fornecido usando o interpolador padrão.
* [*transition*.attrTween](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_attrTween) - entre o atributo fornecido usando um interpolador personalizado.
* [*transition*.style](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_style) - entre a propriedade de estilo fornecida usando o interpolador padrão.
* [*transition*.styleTween](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_styleTween) - interpolação da propriedade de estilo fornecida usando um interpolador personalizado.
* [*transition*.text](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_text) - defina o conteúdo do texto quando a transição começar.
* [*transition*.textTween](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_textTween) - entre o texto usando um interpolador personalizado.
* [*transition*.remove](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_remove) - remove os elementos selecionados quando a transição termina.
* [*transition*.tween](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_tween) - execute o código personalizado durante a transição.
* [*transition*.delay](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_delay) - especifique o atraso por elemento em milissegundos.
* [*transition*.duration](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_duration) - especifique a duração por elemento em milissegundos.
* [*transition*.ease](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_ease) - especifique a função de atenuação.
* [*transition*.easeVarying](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_easeVarying) - especifica uma fábrica de funções de atenuação.
* [*transition*.end](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_end) - uma promessa que resolve quando uma transição termina.
* [*transition*.on](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_on) - aguarda o final de uma transição.
* [*transition*.each](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_each) - chama uma função para cada elemento.
* [*transition*.call](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_call) - chama uma função com esta transição.
* [*transition*.empty](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_empty) - retorna verdadeiro se esta transição estiver vazia.
* [*transition*.nodes](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_nodes) - retorna uma matriz de todos os elementos selecionados.
* [*transition*.node](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_node) - retorna o primeiro elemento (não nulo).
* [*transition*.size](https://github.com/d3/d3-transition/blob/v3.0.0/README.md#transition_size) - retorna a contagem de elementos.

## [Zoom (d3-zoom)](https://github.com/d3/d3-zoom/tree/v3.0.0)

Pan e zoom no SVG, HTML ou Canvas usando o mouse ou a entrada de toque.

* [d3.zoom](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom) - cria um comportamento de zoom.
* [*zoom*](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#_zoom) - aplica o comportamento de zoom aos elementos selecionados.
* [*zoom*.transform](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_transform) - altera a transformação dos elementos selecionados.
* [*zoom*.translateBy](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_translateBy) - traduz a transformação para os elementos selecionados.
* [*zoom*.translateTo](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_translateTo) - traduz a transformação para os elementos selecionados.
* [*zoom*.scaleBy](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_scaleBy) - dimensiona a transformação para os elementos selecionados.
* [*zoom*.scaleTo](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_scaleTo) - dimensiona a transformação para os elementos selecionados.
* [*zoom*.constrain](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_constrain) - substitui a lógica de restrição de transformação.
* [*zoom*.filter](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_filter) - controla quais eventos de entrada iniciam o zoom.
* [*zoom*.touchable](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_touchable) - defina o detector de suporte ao toque.
* [*zoom*.wheelDelta](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_wheelDelta) - substitui a escala para eventos de roda.
* [*zoom*.extent](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_extent) - defina a extensão da viewport.
* [*zoom*.scaleExtent](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_scaleExtent) - defina o intervalo de escala permitido.
* [*zoom*.translateExtent](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_translateExtent) - defina a extensão do mundo com zoom.
* [*zoom*.clickDistance](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_clickDistance) - defina o limite de distância do clique.
* [*zoom*.tapDistance](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_tapDistance) - defina o limite de distância de toque.
* [*zoom*.duration](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_duration) - defina a duração das transições de zoom.
* [*zoom*.interpolate](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_interpolate) - controle a interpolação das transições de zoom.
* [*zoom*.on](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoom_on) - ouça eventos de zoom.
* [d3.zoomTransform](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoomTransform) - obtenha a transformação de zoom para um determinado elemento.
* [*transform*.scale](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_scale) - escala uma transformação pelo valor especificado.
* [*transform*.translate](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_translate) - traduz uma transformação pelo valor especificado.
* [*transform*.apply](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_apply) - aplique a transformação ao ponto especificado.
* [*transform*.applyX](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_applyX) - aplique a transformação à coordenada *x* fornecida.
* [*transform*.applyY](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_applyY) - aplique a transformação à coordenada *y* fornecida.
* [*transform*.invert](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_invert) - cancela a aplicação da transformação no ponto especificado.
* [*transform*.invertX](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_invertX) - cancela a aplicação da transformação à coordenada *x* fornecida.
* [*transform*.invertY](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_invertY) - cancela a aplicação da transformação à coordenada *y* fornecida.
* [*transform*.rescaleX](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_rescaleX) - aplique a transformação ao domínio de uma escala *x*.
* [*transform*.rescaleY](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_rescaleY) - aplique a transformação a um domínio de escala *y*.
* [*transform*.toString](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#transform_toString) - formate a transformação como uma string de transformação SVG.
* [d3.zoomIdentity](https://github.com/d3/d3-zoom/blob/v3.0.0/README.md#zoomIdentity) - a transformação de identidade.
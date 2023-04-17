**D3** (**Data-Driven Documents** ou **D3.js**) é uma biblioteca JavaScript para visualizar dados usando padrões da web. O D3 ajuda você a dar vida aos dados usando SVG, Canvas e HTML. O D3 combina técnicas poderosas de visualização e interação com uma abordagem baseada em dados para manipulação de DOM, oferecendo a você todos os recursos dos navegadores modernos e a liberdade de projetar a interface visual certa para seus dados.

## Recursos

* [Introdução](https://observablehq.com/@d3/learn-d3)
* [Referência da API](/d3/d3/blob/main/API.md)
* [Releases](https://github.com/d3/d3/releases)
* [Exemplos](https://observablehq.com/@d3/gallery)
* [Tutoriais](Tutorials)
* [Plugins](Plugins)

### Ajuda e comunidade

* [Stack Overflow](http://stackoverflow.com/questions/tagged/d3.js)
* [Google Group](http://groups.google.com/group/d3-js)
* [Slack](https://d3js.slack.com) ([Invite](https://d3-slackin.herokuapp.com/))
* [Gitter](https://gitter.im/d3/d3)
* IRC: #d3.js on irc.freenode.net

### Traduções (não oficiais)

* [한국어](/zziuni/d3/wiki)
* [日本語](/d3/d3/wiki/JP-Home)
* [中文手册](API--%E4%B8%AD%E6%96%87%E6%89%8B%E5%86%8C)
* [中文手册v4](https://github.com/xswei/d3js_doc)
* [简体中文](CN-Home)
* [繁體中文](TW-Home)
* [Русский](API-Reference-\(русскоязычная-версия\))
* [Türkçe](/ahmetkurnaz/d3/wiki)
* [Indonesian](/widiantonugroho/d3/wiki)
* [Português](/jeanbauer/d3/wiki)
* [Español](/19cah/d3/wiki)

## Começando

[Observable](https://observablehq.com/?utm_source=d3js-org&utm_medium=banner&utm_campaign=try-observable) é a maneira mais rápida de começar a trabalhar com D3. Leia a [introdução](https://observablehq.com/@d3/learn-d3) ou navegue na [galeria de exemplos D3](https://observablehq.com/@d3/gallery?utm_source=d3js-org&utm_medium=banner&utm_campaign =try-observable) para inspiração e, em seguida, pegue um notebook!

## Instalando

Veja https://github.com/d3/d3/blob/main/README.md#installing

## Ambientes suportados

O D3 5+ suporta navegadores recentes, como Chrome, Edge, Firefox e Safari. D3 4 e abaixo também suporta IE 9+. Partes do D3 podem funcionar em navegadores mais antigos, pois muitos módulos D3 têm requisitos mínimos. Por exemplo, [d3-selection](https://github.com/d3/d3-selection) usa a [API de seletores](http://www.w3.org/TR/selectors-api/) Nível 1, mas você pode pré-carregar [Sizzle](http://sizzlejs.com/) para compatibilidade. Você precisará de um navegador moderno para usar [SVG](http://www.w3.org/TR/SVG/) e [CSS3 Transitions](http://www.w3.org/TR/css3-transitions/ ). D3 não é uma camada de compatibilidade, portanto, se o seu navegador não oferece suporte aos padrões, você está sem sorte. Desculpe!

D3 também roda em [Node](http://nodejs.org/) e [web workers](http://www.whatwg.org/specs/web-apps/current-work/multipage/workers.html). Para usar o DOM no Node, você deve fornecer sua própria implementação de DOM; [JSDOM](https://github.com/tmpvar/jsdom) é recomendado. Para evitar a definição de um `document` global, passe um elemento DOM para d3.select ou um NodeList para d3.selectAll, assim:

```js
import {select} from "d3-selection";
import {JSDOM} from "jsdom";

const jsdom = new JSDOM(html);
const svg = select(jsdom.window.document.body).append("svg");
```

Ao usar o D3 em um ambiente compatível com [módulos ES](http://exploringjs.com/es6/ch_modules.html), você pode importar o pacote D3 padrão como um namespace:

```js
import * as d3 from "d3";
```

Se você deseja importar um módulo D3 que não está incluído no pacote padrão, deve atribuir a ele um namespace separado:

```js
import * as d3 from "d3";
import * as d3GeoProjection from "d3-geo-projection";
```

Por esse motivo, o padrão preferido é importar símbolos dos [módulos D3](https://github.com/d3) diretamente, em vez de usar o pacote padrão:

```js
import {select, selectAll} from "d3-selection";
import {geoPath} from "d3-geo";
import {geoPatterson} from "d3-geo-projection";
import "d3-transition";
```

Se você estiver usando um bundler, certifique-se de que seu bundler esteja configurado para consumir o ponto de entrada `modules` no package.json. Consulte [resolve.mainFields](https://webpack.js.org/configuration/resolve/#resolve-mainfields) do webpack, por exemplo.

## Desenvolvimento Local

Os navegadores impõem permissões de segurança estritas para impedir que você leia arquivos do sistema de arquivos local. Para desenvolver localmente, você deve executar um servidor web local em vez de usar file://…. O [http-server](https://www.npmjs.com/package/http-server) do Node é recomendado. Para instalar:

```
npm install -g http-server 
```

Para executar:

```
http-server & 
```

Isso iniciará o servidor em [http://localhost:8080](http://localhost:8080) a partir do diretório de trabalho atual.

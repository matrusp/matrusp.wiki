Guia de estilo de CSS e SCSS
============================

Seguimos este [guia de estilo](http://codeguide.co/) (criado por [Mark Otto](http://mdo.fm/), o criador do [Bootstrap](http://expo.getbootstrap.com/)) com algumas modificações. Seções modificadas possuem um "*" no fim do nome.

Lista de conteúdo
-----------------
 - [Ordem de declarações](#declaration-order)
 - [Comentários](#comments)*
 - [Pesquisa considerada nas decisões](#research)
 - [Questões e TODOs](#questions-and-todos)


<a name="declaration-order"></a>
## Ordem de declarações

Optamos por **separar conceitualmente** as declarações para **melhorar a compreensão** dos arquivos SCSS. 

Isto contrapõe as recomendações do Google, por exemplo, que opta por ordenar alfabeticamente. Entretanto, considerando o tamanho do nosso projeto e da equipe, mantermos a consistência não é um problema grande como para deles.

#### Exemplo 

[Lista completa](https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/recess.txt) das propriedades em ordem.

```css
.declaration-order {
  /* Positioning */
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 100;

  /* Box-model */
  display: block;
  float: right;
  width: 100px;
  height: 100px;

  /* Typography */
  font: normal 13px "Helvetica Neue", sans-serif;
  line-height: 1.5;
  color: #333;
  text-align: center;

  /* Visual */
  vertical-align: middle;
  cursor: pointer;
  background-color: #f5f5f5;
  border: 1px solid #e5e5e5;
  border-radius: 3px;

  /* Misc */
  opacity: 1;
}
```


<a name="comments"></a>
## Comentários

Utilizaremos comentários desta forma:
```scss
// Meaningful comment presenting context or motivation with no more
// than 72 characters, keeping it consistent with commits comments.
```
Em contraponto ao comentário padrão do CSS e outros estilos:
```scss
/* Normal CSS comment */

/**
 * Another type of comment
 * useful in its own right
 * but not in this project
 */

// Right type but too long of a comment, and so lacks consistency with other practices in the project
```

Isto se deve ao fato do **SASS eliminar estes comentários** do primeiro tipo, ou seja, o **arquivo final** CSS gerado será **livre de comentários**. 

A *única exceção* a isso é um comentário inicial no arquivo X (TODO qual arquivo? _application.scss? _base_themes.scss?). Sua função é direcionar para esse repositório qualquer pessoa que esteja olhando o arquivo CSS no browser, que é o único lugar onde ele pode ser encontrado sozinho, sem os arquivos SCSS.


<a name="research"></a>
## Pesquisa considerada nas decisões
Guia utilizado
 - [Code Guide](http://codeguide.co/) por [Mark Otto](http://mdo.fm/) criador do [Bootstrap](http://expo.getbootstrap.com/)

Boas alternativas
 - [CSS rule order](http://9elements.com/css-rule-order/) por [9 Elements](http://9elements.com/)
 - [Idiomatic CSS](https://github.com/necolas/idiomatic-css) por [Nicolas Gallagher](http://nicolasgallagher.com/)
 - [Concentric CSS](http://rhodesmill.org/brandon/2011/concentric-css/) ([GitHub](https://github.com/brandon-rhodes/Concentric-CSS/blob/master/style.css)) por [Brandon Rhodes](http://rhodesmill.org/brandon/)

Outros
 - [Pesquisa sobre como os desenvolvedores organizam as declarações CSS](https://css-tricks.com/poll-results-how-do-you-order-your-css-properties/) feita pelo site [CSS-Tricks](https://css-tricks.com)
 - [Guia de estilo do Google](https://google.github.io/styleguide/htmlcssguide.xml#Declaration_Order) para desenvolvimento interno na empresa
 - [Pesquisa no Google: "how to order css declarations"](https://www.google.com.br/search?q=how%20to%20order%20css%20declarations)
 

<a name="questions-and-todos"></a>
## Questões a serem consideradas

- [ ] Utilizar [SCSS Lint](https://github.com/brigade/scss-lint)?
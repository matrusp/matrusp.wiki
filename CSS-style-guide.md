Guia de estilo de CSS e SCSS
============================

The following document outlines a reasonable style guide for CSS development. These guidelines strongly encourage the use of existing, common, sensible patterns. They should be adapted as needed to create your own style guide. (Parágrafo retirado [daqui](https://github.com/necolas/idiomatic-css)).

Lista de conteúdo
-----------------

 - [Ordem de declarações](#declaration-order)
 - [Questões a serem consideradas e TODOs](#considering)

<a name="declaration-order"></a>
## Ordem de declarações

Optamos por **separar conceitualmente** as declarações para **melhorar a compreensão** dos arquivos CSS. 

Isto contrapõe as recomendações do Google, por exemplo, que opta por ordenar alfabeticamente. Entretanto, considerando o tamanho do nosso projeto e da equipe, mantermos a consistência não é um problema grande como para deles. 

Ver os [recursos considerados](#declaration-order-research) ao tomar esta decisão.

### Exemplo 

[Lista completa das propriedades](https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/recess.txt) em ordem, seguindo o [guia do Mark Otto](http://codeguide.co/#css-declaration-order). Esta lista está dentro do projeto [SCSS Lint](https://github.com/brigade/scss-lint).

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
  cursor: pointer;

  /* Visual */
  background-color: #f5f5f5;
  border: 1px solid #e5e5e5;
  border-radius: 3px;

  /* Misc */
  opacity: 1;
}
```
<a name="declaration-order-research"></a>
#### Recursos considerados
Entraram na decisão final
 - [Code Guide](http://codeguide.co/#css-declaration-order) por [Mark Otto](http://mdo.fm/) criador do [Bootstrap](http://expo.getbootstrap.com/)
 - [CSS rule order](http://9elements.com/css-rule-order/) por [9 Elements](http://9elements.com/)
 - [Idiomatic CSS](https://github.com/necolas/idiomatic-css) por [Nicolas Gallagher](http://nicolasgallagher.com/)
 - [Concentric CSS](http://rhodesmill.org/brandon/2011/concentric-css/) ([GitHub](https://github.com/brandon-rhodes/Concentric-CSS/blob/master/style.css)) por [Brandon Rhodes](http://rhodesmill.org/brandon/)

Utilizados para contrastar
 - [Pesquisa sobre como os desenvolvedores organizam as declarações CSS](https://css-tricks.com/poll-results-how-do-you-order-your-css-properties/) feita pelo site [CSS-Tricks](https://css-tricks.com)
 - [Guia de estilo do Google](https://google.github.io/styleguide/htmlcssguide.xml#Declaration_Order) para desenvolvimento interno na empresa
 - [Pesquisa no Google: "how to order css declarations"](https://www.google.com.br/search?q=how%20to%20order%20css%20declarations)
 
<a name="considering"></a>
## Questões a serem consideradas

- [ ] Utilizar [SCSS Lint](https://github.com/brigade/scss-lint)?

Guia de estilo de (S)CSS
=====================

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

```css

.selector {
  /* Positioning */
  position: absolute;
  z-index: 10;
  top: 0;
  right: 0;

  /* Display & Box Model */
  display: inline-block;
  overflow: hidden;
  box-sizing: border-box;
  width: 100px;
  height: 100px;
  padding: 10px;
  border: 10px solid #333;
  margin: 10px;

  /* Color */
  background: #000;
  color: #fff;
  
  /* Text */
  font-family: sans-serif;
  font-size: 16px;
  line-height: 1.4;
  text-align: right;

  /* Other */
  cursor: pointer;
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
- [ ] Incluir uma página com um exemplo completo da ordem a ser seguida [como esse].(https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/recess.txt)
- [ ] O exemplo ainda não está completo, não leva em consideração todos os recursos citados!

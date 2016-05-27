Guia de estilo de CSS
=====================

The following document outlines a reasonable style guide for CSS development. These guidelines strongly encourage the use of existing, common, sensible patterns. They should be adapted as needed to create your own style guide. (Parágrafo retirado [daqui](https://github.com/necolas/idiomatic-css)).

Lista de conteúdo
-----------------

1. [Ordem de declarações](#declaration-order)


<a name="declaration-order"></a>
## 1. Ordem de declarações

Optamos por **separar conceitualmente** as declarações para **melhorar a compreensão** dos arquivos CSS. 

Isto contrapõe as recomendações do Google, por exemplo, que opta por ordenar alfabeticamente. Entretanto, considerando o tamanho do nosso projeto e da equipe, mantermos a consistência não é um problema grande como para deles. 

Ver os [recursos considerados](#declaration-order-research) ao tomar esta decisão.

### Exemplo 

Ainda não está completo, não leva em consideração todos os recursos abaixo citados!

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
 - [CSS and HTML code guide](http://codeguide.co/#css-declaration-order)
 - [CSS ordering rule](http://9elements.com/css-rule-order/) by [9 Elements](http://9elements.com/)
 - [Idiomatic CSS](https://github.com/necolas/idiomatic-css) by [Nicolas Gallagher](http://nicolasgallagher.com/)
 - [CSS-Tricks poll on how developers do it](https://css-tricks.com/poll-results-how-do-you-order-your-css-properties/)
 - [Google style guide](https://google.github.io/styleguide/htmlcssguide.xml#Declaration_Order)
 - [Generic google search](https://www.google.com.br/search?q=how%20to%20order%20css%20declarations)
 
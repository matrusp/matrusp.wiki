Como contribuir para o MatrUSP
==============================

**Bem-vindo**! E que bom que você pensa em contribuir para o MatrUSP! :smiley: :facepunch:

Buscamos construir uma base de código que torne *fácil* a *compreensão* da estrutura do software e que seja *clara*, *objetiva* e *uniforme*. Com essa finalidade, procuramos as melhores práticas a serem adotadas em cada etapa do desenvolvimento e, em alguns casos, adaptamos o que for necessário ou conveniente. Todas as decisões tomadas, assim como suas fundamentações e justificações, serão documentadas nesta wiki. Qualquer dúvida pesquise aqui primeiro.

SASS
-------------------
Rode `ruby -v`. Caso necessite, [instale Ruby](https://www.ruby-lang.org/pt/documentation/installation/).

Rode `sass -v`. Caso necessite, [instale Sass](http://sass-lang.com/install).

Dentro do diretório do projeto, execute este comando:
``` shell
sass --watch styles/sass:styles/css
```

Itens **exigidos** para o padrão adotado (arbitrariamente)
----------------------------------------------------------
 - Todo código e texto que **não** será apresentado a algum usuário (*diferente* deste que você está lendo) será escrito em **inglês**. Isso inclui as mensagens de *commits* e *comentários* no código, por exemplo
 - **Sempre** seguir estas [7 regras para escrever um bom commit](http://chris.beams.io/posts/git-commit/#seven-rules)
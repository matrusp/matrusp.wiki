Como contribuir para o MatrUSP
==============================

**Bem-vindo**! E que bom que você pensa em contribuir para o MatrUSP! :smiley: :facepunch:

Buscamos construir uma base de código que torne _fácil_ a _compreensão_ da estrutura do software e que seja *clara*, *objetiva* e *uniforme*. Com essa finalidade, procuramos as melhores práticas a serem adotadas em cada etapa do desenvolvimento e, em alguns casos, adaptamos o que for necessário ou conveniente. Todas as decisões tomadas, assim como suas fundamentações e justificações, serão documentadas nesta wiki. Qualquer dúvida pesquise aqui primeiro.

Todo código e texto que **não** será apresentado a algum usuário (*diferente* deste que você está lendo) será escrito em **inglês**, com exceção de _issues_ e _milestones_. Isso inclui as mensagens de *commits* e *comentários* no código, por exemplo.

SASS
----
Rode `ruby -v`. Caso necessite, [instale Ruby](https://www.ruby-lang.org/pt/documentation/installation/).

Rode `sass -v`. Caso necessite, [instale Sass](http://sass-lang.com/install).

Dentro do diretório do projeto, execute este comando:
``` shell
sass --watch styles/sass:styles/css
```

JsDoc
-----
Rode `npm -v`. Caso necessite, [instale Node.js](https://nodejs.org/en/).

Instale _globalmente_ o JsDoc:
``` shell
sudo npm install jsdoc -g
```
_(Observação: a instalação é global por praticidade, se quiser testar, pode instalar localmente)_


Siga o [padrão do JsDoc](http://usejsdoc.org/) para criar construtores, funções, etc.

Commits
-------
Seguir estas [7 regras para escrever um bom commit](http://chris.beams.io/posts/git-commit/#seven-rules)

Misc
----
Identar com 2 espaços. ([Como fazer para Sublime Text](http://stackoverflow.com/questions/9474090/how-do-i-force-sublime-text-2-to-indent-two-spaces-per-tab))
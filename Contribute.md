Como contribuir para o MatrUSP
==============================

**Bem-vindo**! E que bom que você pensa em contribuir para o MatrUSP! :smiley: :facepunch:

Buscamos construir uma base de código que torne _fácil_ a _compreensão_ da estrutura do software e que seja *clara*, *objetiva* e *uniforme*. Com essa finalidade, procuramos as melhores práticas a serem adotadas em cada etapa do desenvolvimento e, em alguns casos, adaptamos o que for necessário ou conveniente. Todas as decisões tomadas, assim como suas fundamentações e justificações, serão documentadas nesta wiki. Qualquer dúvida pesquise aqui primeiro.

Todo código e texto que **não** será apresentado a algum usuário (*diferente* deste que você está lendo) será escrito em **inglês**, com exceção de _issues_ e _milestones_. Isso inclui as mensagens de *commits* e *comentários* no código, por exemplo.

Commits
-------
Seguir estas [7 regras para escrever um bom commit](http://chris.beams.io/posts/git-commit/#seven-rules).

Identação
---------
Identar com 2 espaços. ([Como fazer para Sublime Text](http://stackoverflow.com/questions/9474090/how-do-i-force-sublime-text-2-to-indent-two-spaces-per-tab))

SASS
----
Rode `ruby -v`. Caso necessite, [instale Ruby](https://www.ruby-lang.org/pt/documentation/installation/).

Rode `sass -v`. Caso necessite, [instale Sass](http://sass-lang.com/install).

No diretório raiz do projeto, execute este comando:
``` shell
sass --watch styles/sass:styles/css
```

JsDoc
-----
Rode `npm -v`. Caso necessite, [instale Node.js](https://nodejs.org/en/).

Instale _globalmente_ o JsDoc:
``` shell
sudo npm install jsdoc --global
```

No diretório raiz do projeto, execute este comando para atualizar a documentação:
``` shell
jsdoc js/*.js --destination js/docs
```
E abra a documentação em `http://.../matrusp/js/doc`.

[Aqui](http://speakingjs.com/es5/ch29.html) tem uma boa referência para entender como usar as tags do JSDoc.

Siga [os padrões do JsDoc](http://usejsdoc.org/) para criar comentários no código sobre construtores, funções, etc.

#### DocStrap
O [DocStrap](https://github.com/docstrap/docstrap) é apenas um aplicador de temas para o JSDoc.

Se **não** for em mac, provavelmente o path `/usr/local/lib/node_modules/...` deve ser outro.
``` shell
npm install ink-docstrap -g
jsdoc js/*.js -t /usr/local/lib/node_modules/ink-docstrap/template -c js/jsdoc_conf.json -d js/docs
```
Ele utiliza o `js/jsdoc_conf.json` para escolher o tema e configurar o site da documentação.

_(Observação: a instalação global é por praticidade, se quiser testar, claro que pode instalar tanto o JSDoc quanto o DocStrap localmente. Se instalar algum (ou ambos) localmente deve incluir o `/algum/caminho/node_modules/*` no `.gitignore` e mudar esse texto.)_.
Onde fica o resultado do PMD
`C:\Program Files (x86)\Jenkins\workspace\bd\BD\target`

Exemplo shell do professor

If you want, you can create a shell script in your Ubuntu server, for example:

    #!/bin/sh
    #
    clear
    git clone https://github.com/rodrigoprestesmachado/cooperative-editor
    cd cooperative-editor
    mvn replacer:replace compiler:compile resources:resources war:war wildfly:deploy
    cd ..
    rm -Rf cooperative-editor
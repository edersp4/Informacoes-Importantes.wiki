### Comandos do docker

################       docker commands      ########################

docker ps = exibe os container ativos

docker ps -a = exibe todos os container inclusive os parados

docker run -it ubuntu = vai para o terminal do ubuntu
ctrl + d = sai do terminal interativo do ubuntu

docker start [hash da imagem] = inicia a imagem

docker stop [hash da imagem] = pára a imagem

docker start -a -i 04f = conecta com o terminal do ubuntu e deixa no modo do terminal iterativo

docker rm [hash da imagem] = remove a imagem

docker container prune = remove todos os container inativos

docker images = mostra todas as imagens baixadas

docker rmi hello-world = remove a imagem

docker run -d -P dockersamples/static-site = -d Significa que nao quer que o terminal fique amarrado ,
-P para ele criar uma porta para usar no maquina externa

docker port [hash] = mostra a porta que esta rodando 

docker-machine ip = mostra o ip da maquina virtual

docker run -d -P --name meu-site dockersamples/static-site = --name é para colocar um nome para o container

docker run -d -p 12345:80 dockersamples/static-site = com o p minusculo eu escolho a porta para usar externamente


docker run -d -P -e AUTHOR="EDERSON DA SILVA" dockersamples/static-site = O -e significa set variavel de ambiente

docker ps -q = retorna apenas os hashs

docker stop $(docker ps -q) = pára todos os container ativos

#### Criando volumes ##########

docker run -v "/var/www" ubuntu = está criando volumes que persistem as imagens , ou seja , mesmo que seja removido
ele vai gravar as informações

docker inspect [hash] = mostra as informações das instancias




#########     MYSQL #####################

docker run -d -p 3307:3306 --name banco-testes -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql = criar o mysql sem senha e sem persistir

docker run -d -p 3306:3306 --name banco-desenv -e MYSQL_ROOT_PASSWORD=java@123 -v "/var/banco" mysql = criar o mysql sem senha e com persistencia


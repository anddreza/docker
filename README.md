Gerar imagem: 
docker build -t sprint-boot-hello-world:1.0 .

Run
docker run sprint-boot-hello-world:1.0

Rodar em portas 
docker ps
docker stop (id)
docker run -P sprint-boot-hello-world:1.0


## Ciclo de vida do container

### 1. Iniciar um container com todo os passoa manuais
*  Download da imagem
``
$ docker image pull bash:latest
``
* Lista imagens locais
``
$ docker image ls
``
* Cria o container
``
$ docker container create --name mybash bash:latest
``

### 2. Verificar se o container estar em execução
* Verifica se o container está em execução
``
$ docker ps # mostra os containers em execução 
``
* Verifica os containers criados
``
docker ps -a #mostra todos os containeres
``
* Visualização:
``
CONTAINER ID | IMAGE | COMMAND | CREATED | STATUS | PORTS | NAMES
``

### 3. Iniciando o container
``
docker start mybash
``
* Verificar novamente se o container está em execução
`` 
docker ps
``
Criar o contianer em modo interativo

``
$ docker container create -it --name mybash bash:latest 
``

``
$ docker start -ai mybash #inicia interativo e anexado
``
- Sair do container com ele anexado
``
Ctrl + P Crtl+Q # <- Sequencia de dettach
``

### 4. Anexar ao container em execução 
``
$ docker attach mybash #anexa ao container
Ctrl + P Crtl+Q 
``

### 5. Executar um segundo comando no container
``
$ docker exec -it mybash /usr/local/bin/bash
``

``ps -ef # Verificando processos dentro do container``


### 6. Utilizando executando comando dentro do container
``docker run --rm bash:latest ps -ef``
``docker ps -a``

--rm: quando o container entrar no modo stop será removido

### 1. Sistema de arquivos de container
```
$ touch /tpm/hostfile.txt
$ docker run -it bash
# ls /tmp
# touch /tmp/containerfile.txt
Crtl + P Crtl+ Q
$ ls /tmp
```


### 1. Montando arquivos locais no container
```
$ mkdir mydir
$ touch mydir/myhostfile.txt
$ docker run -it --rm -v ./mydir:/mydir bash
# ls /mydir
# touch /mydir/mycontainerfile.txt
# exit 
$ ls ./mydir
```

-v: ligação, pegue o diretório atual e escreva dentro do diretório indicado, vai começar a ver o que foi feito fora do diretório 

Linguagem mais técnica: Cria uma montagem de volume

### 2. Executando um comando com variável de ambiente
```
$ docker run -it -e POSGRAD=PUC --name mybash bash:latest
# echo $POSGRAD
```

-e permite definir variáveis de ambiente dentro do container. No exemplo: POSGRAD=PUC (	Nome e valor da variável)
 
### 3. Iniciando um container desanexado
```
$ docker run -d --name mynginx nginx:latest
$ docker ps
```

# LAB 4: REDE
### 1. UTilizando um container com rede 

```
$ docker run -d --name mynginx nginx
$ docker ps
```
SAÍDA: CONTAINER ID | IMAGE | COMMAND | CREATED | STATUS | PORTS | NAMES


```$curl http://localhost```

### 4. Utilizando um container com rede

```
docker exec --it mynginx -- /bin/bash
# curl http://localhost
# exit 
docker stop myngnix
docker rm myngnix
```

### 5. Utilizando um container com rede publicando uma porta
```
docker run -d --publish 8080:80 nginx
# curl http://localhost
docker stop myngnix
docker rm myngnix
```
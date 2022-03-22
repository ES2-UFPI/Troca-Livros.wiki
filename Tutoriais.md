# Tutoriais

## Tutorial golang

Se preferir assistir o vídeo da instalação [clique aqui:](https://youtu.be/0wlkcPiMG9o)

1. Instalando GO 
    
Baixe o instalador: https://go.dev/dl/

Instale GO ao clicar duas vezes no arquivo de download. Siga a instalação a partir das janelas que vão aparecer na sua tela.

2. Tutorial em vídeo: https://youtu.be/0wlkcPiMG9o

## Tutorial Android Studio

Se preferir assistir o vídeo da instalação [clique aqui:](https://youtu.be/hFzxhUlMkjI)

1. Instalando Android Studio 
    
Baixe o instalador: https://developer.android.com/studio?hl=pt&gclid=CjwKCAjw_tWRBhAwEiwALxFPoTpCetr75RET_ctptPmqMNOS4T-keVUQeavkdoNV1ZBRkeUGXV8WoBoCixwQAvD_BwE&gclsrc=aw.ds

Instale o Android Studio ao clicar duas vezes no arquivo de download. Siga a instalação a partir das janelas que vão aparecer na sua tela.

2. Tutorial em vídeo: https://youtu.be/hFzxhUlMkjI

## Tutorial Docker

Se preferir assistir o vídeo da instalação [clique aqui:](https://youtu.be/-VmslGOjrfs)

1. Instalando Docker

Neste projeto usaremos um servidor Linux debian para hospedar nosso backend, que
funcionará com docker.

Para instalar docker dirija-se ao site da documentação do docker:

https://docs.docker.com/

Lá, procure por instalação e selecione a versão SERVER Debian. Em uma instalação limpa doDebian, existe um pacote com docker, mas seguindo o princípio de estabilidade dessa distribuição, essa versão do docker é ultrapassada. Vai ser preciso então adicionar o repositório oficial do docker necessário para instalar e manter a ferramenta atualizada com a fonte. Seguido os passos necessários até *"Install docker engine 1."* na documentação, docker está instalado, e pode ser testado o funcionamento do pacote com o comando

    docker run hello-world

(O comando deve ser executando como root, caso contrário terá problemas de permissão. Debian não vem com o comando "sudo" já instalado, deve ser instalado.). Caso haja problemas de permissão ou deseja-se que algum usuário específico tenha permissão para executar comando docker, deve-se adicionar o usuário no grupo "docker", que deve ser criado se já não existir após a instalação, e adicionar o usuário a este grupo (passo presente no link:

https://docs.docker.com/engine/install/linux-postinstall/).

## Tutorial Docker-Compose

Se preferir assistir o vídeo da instalação [clique aqui:](https://youtu.be/44WCGyCJP8A)

Docker-compose  é uma ferramenta para facilitar definição dos componentes
da infraestrutura de uma aplicação que usaria multiplos containers. São usados
arquivos YAML para a definição da estrutura dos containers.

Para a instalação vá a documentação oficial do Docker-Compose:

https://docs.docker.com/compose/install/

Para baixar a versão atual estável do Docker Compose execute o comando na máquina:

    sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

O executável ainda precisa ser concedido permissão de execução, com o comando:

    sudo chmod +x /usr/local/bin/docker-compose

Para testar a instalação:

    docker-compose --version
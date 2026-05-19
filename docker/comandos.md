* Comandos Docker para o dia a dia

- `docker run`: Este comando é usado para criar e iniciar um novo container a partir de uma imagem. Ele pode ser usado com várias opções para configurar o comportamento do container, como mapeamento de portas, volumes, variáveis de ambiente, etc.
    - Exemplo: `docker run -p 80:80 nginx` para iniciar um container do Nginx e expor a porta 80 para a máquina host.
    - Exemplo: `docker run -d --name nginx-container nginx` para iniciar um container do Nginx em segundo plano (detached mode) e nomeá-lo como "nginx-container".

- `docker ps`: Este comando lista os containers em execução no momento. Ele exibe informações como o ID do container, a imagem usada, o comando que está sendo executado, o status e as portas expostas.
    - `docker ps -a`: Esta variação do comando `docker ps` lista todos os containers, incluindo os que estão parados.

- `docker stop`: Este comando é usado para parar um container em execução. Você pode usar o ID do container ou o nome para especificar qual container deseja parar.
    - Exemplo: `docker stop <container_id>` para parar um container específico.

- `docker rm`: Este comando é usado para remover um container. Ele pode ser usado para remover containers parados ou em execução, mas é necessário parar o container antes de removê-lo.
    - Exemplo: `docker rm <container_id>` para remover um container específico.

- `docker images`: Este comando lista as imagens disponíveis no seu sistema. Ele exibe informações como o ID da imagem, o nome, a tag e o tamanho.

- `docker rmi`: Este comando é usado para remover uma imagem do seu sistema. Você pode usar o ID da imagem ou o nome para especificar qual imagem deseja remover.
    - Exemplo: `docker rmi <image_id>` para remover uma imagem específica.

- `docker logs`: Este comando exibe os logs de um container em execução. Ele pode ser útil para depuração e monitoramento do comportamento do container.
    - Exemplo: `docker logs <container_id>` para visualizar os logs de um container específico.

- `docker exec`: Este comando é usado para executar um comando dentro de um container em execução. Ele pode ser útil para acessar o terminal do container ou executar comandos específicos dentro do ambiente do container.
    - Exemplo: `docker exec -it <container_id> bash` para acessar o terminal do container usando o shell Bash.

- `docker build`: Este comando é usado para construir uma imagem a partir de um Dockerfile. Ele lê as instruções do Dockerfile e cria uma nova imagem com base nessas instruções.
    - Exemplo: `docker build -t minha-imagem .` para construir uma imagem com o nome "minha-imagem" a partir do Dockerfile localizado no diretório atual.

- `docker pull`: Este comando é usado para baixar uma imagem do Docker Hub ou de um registro de imagens privado. Ele pode ser usado para obter imagens pré-construídas ou para atualizar uma imagem existente.
    - Exemplo: `docker pull nginx` para baixar a imagem oficial do Nginx do Docker Hub.

- `docker push`: Este comando é usado para enviar uma imagem para o Docker Hub ou para um registro de imagens privado. Ele pode ser usado para compartilhar suas imagens com outras pessoas ou para armazenar suas imagens em um local centralizado.
    - Exemplo: `docker push minha-imagem` para enviar a imagem "minha-imagem" para o Docker Hub.

- `docker rm -f $(docker ps -aq)`: Este comando é usado para remover todos os containers, incluindo os que estão em execução. Ele força a remoção dos containers, mesmo que estejam em execução, e é útil para limpar rapidamente o ambiente de containers.
    - Cuidado: Este comando irá remover todos os containers, então certifique-se de que você realmente deseja fazer isso antes de executá-lo.

- `docker network ls`: Este comando lista as redes Docker disponíveis no seu sistema. Ele exibe informações como o ID da rede, o nome, o driver e o escopo.
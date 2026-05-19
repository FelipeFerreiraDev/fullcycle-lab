* Nginx
    - É um servidor web leve e de alto desempenho, amplamente utilizado para servir conteúdo estático, atuar como proxy reverso e balanceador de carga.
    - Ele é conhecido por sua eficiência, escalabilidade e capacidade de lidar com um grande número de conexões simultâneas.
    - O Nginx é frequentemente usado em conjunto com outros servidores, como o Apache, para melhorar o desempenho e a capacidade de resposta de sites e aplicativos web.
    - Ele é configurado por meio de arquivos de configuração, onde você pode definir regras para roteamento, cache, segurança e outras funcionalidades.
    - O Nginx é uma escolha popular para servidores web devido à sua capacidade de lidar com tráfego intenso e sua flexibilidade na configuração.

Rodando docker run nginx a porta 80 não é exposta, para expor a porta 80 do container para a máquina host, você pode usar a opção `-p` ao executar o comando `docker run`. Por exemplo:

```bash
docker run -p 80:80 nginx
```
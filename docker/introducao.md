* Containers: São uma forma de empacotar e isolar aplicações e suas dependências em um ambiente leve e portátil. Eles compartilham o kernel do sistema operacional, mas possuem seu próprio sistema de arquivos, rede e processos. Isso permite que as aplicações sejam executadas de maneira consistente em diferentes ambientes, desde o desenvolvimento até a produção.
   - Semelhante a uma máquina virtual, mas mais leve e eficiente, pois não precisa de um sistema operacional completo para cada instância.
   - 1º Pilar Namespaces: Isola os processos, rede, usuários e outros recursos do sistema para garantir que os contêineres sejam independentes uns dos outros.
   - 2º Pilar Cgroups: Controla e limita os recursos (CPU, memória, I/O) que um contêiner pode usar, garantindo que um contêiner não consuma recursos excessivos e afete o desempenho dos outros contêineres ou do host.
   - 3º Pilar Filesystem (OverlayFS/UnionFS): Permite que os contêineres utilizem sistemas de arquivos em camadas, onde cada imagem é composta por múltiplas camadas reutilizáveis.

   - Pid: Cada contêiner tem seu próprio espaço de PID, o que significa que os processos dentro do contêiner não podem ver ou interagir com os processos fora do contêiner.
   - User: Cada contêiner tem seu próprio espaço de usuário, o que significa que os usuários dentro do contêiner não têm acesso aos usuários fora do contêiner.
   - Network: Cada contêiner tem seu próprio espaço de rede, o que significa que os contêineres podem ter seus próprios endereços IP, portas e regras de firewall.
   - Diferente de máquinas virtuais, os containers compartilham o kernel do sistema operacional do host.
   - Cada contêiner possui seu próprio sistema de arquivos isolado, mas é possível compartilhar dados através de volumes e bind mounts.

* Imagens: São criadas através de camadas,  onde cada camada representa uma modificação ou adição ao sistema de arquivos. As camadas são empilhadas para formar a imagem final, e cada camada é reutilizável, o que torna as imagens eficientes em termos de armazenamento e transferência.
   - As imagens são imutáveis, o que significa que uma vez criada, ela não pode ser alterada. Para modificar uma imagem, é necessário criar uma nova imagem com as alterações desejadas.
   - As imagens podem ser compartilhadas e distribuídas através de repositórios, como o Docker Hub, permitindo que os desenvolvedores e equipes de operações acessem e usem imagens pré-construídas para suas aplicações.

* Dockerfile: É um arquivo de texto que contém uma série de instruções para construir uma imagem Docker. Ele define o ambiente, as dependências e os comandos necessários para configurar a aplicação dentro do contêiner.
   - As instruções comuns em um Dockerfile incluem:
     - FROM: Especifica a imagem base a ser usada para construir a nova imagem.
     - RUN: Executa comandos durante o processo de construção da imagem, como instalar pacotes ou configurar o ambiente.
     - COPY: Copia arquivos ou diretórios do host para o sistema de arquivos do contêiner.
     - CMD: Define o comando padrão a ser executado quando o contêiner for iniciado.
   - O Dockerfile é usado para automatizar o processo de construção de imagens, garantindo que as imagens sejam criadas de maneira consistente e reproduzível, facilitando o desenvolvimento e a implantação de aplicações em contêineres.

* Docker Host: É a máquina física ou virtual onde o Docker está instalado e onde os contêineres são executados. O Docker Host pode ser um servidor local, uma máquina virtual em um provedor de nuvem ou um cluster de servidores.
   - O Docker Host é responsável por gerenciar os contêineres, as imagens e os recursos do sistema, como CPU, memória e armazenamento.
   - Ele também fornece a infraestrutura necessária para a comunicação entre os contêineres e o mundo exterior, como redes e volumes de armazenamento.
   - Daemon do Docker: O Docker Host executa o daemon do Docker, que é o processo principal responsável por gerenciar os contêineres, as imagens e as redes. O daemon do Docker escuta as solicitações da API do Docker e executa as ações necessárias para criar, iniciar, parar e remover contêineres, bem como para construir e gerenciar imagens.
   - Docker Client: Interface utilizada para se comunicar com o Docker Daemon através da Docker API.
   - Cache: O Docker Host utiliza um sistema de cache para otimizar o processo de construção de imagens. Quando uma imagem é construída, o Docker verifica se as camadas anteriores já foram construídas e armazenadas em cache. Se uma camada já estiver em cache, o Docker pode reutilizá-la, evitando a necessidade de reconstruir a camada do zero. Isso acelera significativamente o processo de construção de imagens, especialmente quando há muitas camadas ou quando as camadas anteriores não foram modificadas.
   - Gerenciamento de volumes: O Docker Host também é responsável por gerenciar os volumes de armazenamento usados pelos contêineres. Os volumes permitem que os dados sejam persistidos mesmo quando os contêineres são removidos ou reiniciados. O Docker Host gerencia a criação, o armazenamento e a remoção dos volumes, garantindo que os dados sejam mantidos de forma segura e acessível para os contêineres que precisam deles.

Dockerfile → Imagem → Container
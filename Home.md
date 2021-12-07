A ideia do projeto é capturar os dados da B3 (Bolsa de valores), armazenar os dados extraído no Storage AWS S3, e em seguida ler essas dados no Amazon Redshift para fazer as analises necessárias;;;;;;;

Para capturar os dados e envia-los para o S3, utilizaremos o Apache Nifi e o Kafka para controlar as entradas em tempo real e assim teremos maior escalabilidade.

# Configurações

Programas necessários:
* Docker
* IDE Python, utilizaremos o vscode no projeto.

## Docker
Para começarmos o projeto primeiro vamos configurar os containers do Nifi e do Kafka.

Crie um arquivo chamado 'docker-compose.yaml' e vamos colocar as seguintes configurações:

version: "3"
services:
  zookeeper-nifi:  # the configuration manager
    hostname: zookeeper-nifi
    container_name: zookeeper-nifi
    image: 'bitnami/zookeeper:latest'
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
    networks:
      - pipeline-data-net

  nifi:
    image: apache/nifi:latest
    hostname: nifi
    container_name: nifi
    ports:
      - 8080:8080 # Unsecured HTTP Web Port
    environment:
      - NIFI_WEB_HTTP_PORT=8080
      - NIFI_CLUSTER_IS_NODE=false
      - NIFI_CLUSTER_NODE_PROTOCOL_PORT=8082
      - NIFI_ZK_CONNECT_STRING=zookeeper-nifi:2181
      - NIFI_ELECTION_MAX_WAIT=1 min
    networks:
      - pipeline-data-net
    volumes:
      - /nifi:/data

  zookeeper-kafka:
    hostname: zookeeper-kafka
    container_name: zookeeper-kafka
    image: wurstmeister/zookeeper
    ports:
      - "2181:2181"
    networks:
      - pipeline-data-net

  kafka:
    image: wurstmeister/kafka
    hostname: kafka
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: kafka
      KAFKA_CREATE_TOPICS: "test:1:1"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper-kafka:2181
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - pipeline-data-net
    
networks:
  pipeline-data-net:
    driver: bridge


Após salvar o arquivo, abra o terminal:
 - vá até a pasta onde está o arquivo: cd </path/dir>
 - vamos instalar os containers: docker-compose up -d
 - para validar se o nifi foi instalado corretamente acesso o caminho: http://localhost:8080/nifi/


## API B3
Para obter os dados da bolsa de valores, a própria B3 disponibiliza uma API paga para isso, mas como o intuíto desse artigo é acadêmico, vamos utilizar uma API gratuita.
Acesse o site https://www.alphavantage.co/

FOTO API_B3

Clique na opção 'GET YOUR FREE API KEY TODAY', preencha as informações solicitadas e anote a key que foi criada:

CADASTRO_API_KEY

Para saber quais informações conseguimos extrair e como extrair, acessar a documentação: https://www.alphavantage.co/support/#api-key







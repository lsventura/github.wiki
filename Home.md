A ideia do projeto é que baseado em algumas informações armazenadas em um banco de dados, iremos capturar os dados de uma API que contem valores da B3, após esses valores extraídos vamos armazena-los no Storage AWS S3 e ler com o Amazon Redshift.
Para esse processo vamos utilizar as seguintes ferramentas:
* Docker
* Nifi
* Kafka
* Postgree SQL
* AWS S3
* AWS Redshift
* Vscode

## Docker

Para iniciar o projeto, vamos precisar configurar os containers do Kafka, Nifi e Postgree SQL.
Crie um diretório chamado "projeto_b3" e dentro dele vamos criar um arquivo de texto com o seguinte conteúdo:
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
      
  postgres-pipeline:
    hostname: postgres-pipeline
    container_name: postgres-pipeline
    image: postgres
    shm_size: 4gb
    environment:
      POSTGRES_PASSWORD: "Postgres2020!"
    ports:
      - "5432:5432"
    volumes:
      - /postgres:/var/lib/postgresql/data 
    networks:
      - pipeline-data-net

networks:
  pipeline-data-net:
    driver: bridge


Salve o arquivo como 'docker-compose.yaml' e feche o arquivo.
No terminal:
 - abra o diretório que acabamos de criar: cd </path/dir>
 - para instalar os containers: docker-compose up -d
 - aguarde alguns minutos e tente acessar o caminho: http://localhost:8080/nifi/
 - caso não tenha êxito nos passos anteriores será necessário analisar o log na execução do container.

## API B3
Agora vamos obter os acessos necessário para extrair dados da bolsa de valores, a própria B3 disponibiliza uma API paga, entretanto como o intuito desse artigo é apenas acadêmico, vamos utilizar uma API gratuita.
Acesse o site https://www.alphavantage.co/

FOTO API_B3

Clique na opção 'GET YOUR FREE API KEY TODAY', preencha as informações solicitadas e anote a key que foi criada:

CADASTRO_API_KEY

Para saber quais informações conseguimos extrair e como extrair, acessar a documentação: https://www.alphavantage.co/support/#api-key

## Postgree SQL
Após chegar aqui, precisaremos mapear quais informações vamos buscar na API, para isso utilizaremos o banco de dados PostgreeSQL.
Acesse o painel do Docker e verifique se nosso container esta em execução

DOCKER EXEMPLO

Como pode ver ele esta em execução, agora abra o terminal e vamos criar nossa tabela com os dados que vamos buscar:
1. Abra o terminal
2. Entre no container do postgres: docker exec -it postgres-pipeline bash
3. Dentro do container, digite: 'psql -U postgres', para acessar o postgres
4. Agora vamos criar nosso database: 'CREATE DATABASE projeto_b3;'
5. Conecte ao database: \c projeto_b3;
6. Crie a tabela para armazenar as informações que vamos buscar: 'create table get_api (ativo varchar, intervalo varchar);'
7. E insira as informações que deseja buscar na API, no nosso exemplo vamos inserir apenas 2 registros: 
7.1.'insert into get_api values ('PETR4.SA','5min');'
7.2.'insert into get_api values ('IBM','5min');'


Com a tabela criada, vamos começar nosso projeto no Nifi.


## Nifi

Para acessar o nifi, entre em seu navegador e acesse http://localhost:8080/nifi/



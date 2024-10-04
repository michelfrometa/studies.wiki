# **TLDR;**
1. If you care about message retention and being able to easily re-process data, Kafka is likely your best option(PERO ES CARO)
1. If you are more concerned with being able to maintain and implement a complex set of routing rules, RabbitMQ is likely your best choice
1. If you’re a small startup looking to get up and running quickly, with minimal overhead, AWS SQS/SNS is a great option given its quick setup and cost structure(SQS pra propagar datos pequenos Payload pequenos referencias etc)


## Diferencia entre evento y mensaje
La principal diferencia conceptual que impregna mensajes y eventos, como hemos visto, es el propósito imperativo y el propósito reactivo. Mientras que la mensajería se centra en enviar mensajes a actores específicos con un enfoque imperativo y directo de “hacer algo”, los eventos funcionan de manera reactiva y desacoplada, donde tenemos el enfoque de “algo sucedió” y los miembros reactivos toman las decisiones apropiadas basadas en este.

Patrones
* FIFO

![image](https://github.com/user-attachments/assets/21dedb40-1ebb-4657-84e3-5185de770e9b)

* LIFO

![image](https://github.com/user-attachments/assets/0daa2cad-a40b-4c7e-b047-488021488d7d)

* FANOUT

![image](https://github.com/user-attachments/assets/bacf6f0c-3f1d-42df-a127-154d1ef93796)

* DLQ - Dead Letter Queues

![image](https://github.com/user-attachments/assets/cb68a340-5c81-4480-b540-ac3d6ba04326)


## Opciones
### Kafka

![image](https://github.com/user-attachments/assets/d0854fde-371c-41d8-aa3f-299d0f06c2c1)

 Plataforma de streaming projetada intencionalmente para lidar com um volume alto de dados, garantindo performance e alta disponibilidade. Un Cluster de Kafka está compuesto de multiples nodos, llamados brokers. Todos los brokers son aptos para recibir cualquier tipo de evento y enviarlos para el tópico informado. La distribución de carga puede ser facilitada por medio de [balanceadores de carga](https://fidelissauro.dev/load-balancing/), [CNAMES de DNS](https://fidelissauro.dev/protocolos-de-rede/)
* **Topic:**
Categoria, o asunto. Os tópicos são distribuídos e balanceados entre diferentes partições para permitir que um grupo maior de consumidores de um mesmo grupo possa dividir a carga de trabalho entre si.

![image](https://github.com/user-attachments/assets/fa9a826f-bbe2-4e09-b12a-2e9677eca462)

* **Partições:**
Partições podem ser vistas como subdivisões de um tópico, garantindo uma distribuição e balanceamento de carga entre todos os dados enviados. As partições dentro de um tópico permitem que dados sejam divididos e distribuídos entre múltiplos brokers do cluster, permitindo que sejam associados a múltiplos consumidores de um mesmo grupo, gerando toda a capacidade de paralelismo proposta pela arquitetura distribuída orientada a eventos. Cada consumidor pode ler uma ou mais partições em paralelo.

![image](https://github.com/user-attachments/assets/cedb8e19-682b-41e8-81fa-78713be6beae)


* **Fatores de Replicação:**
Permite a alta disponibilidade(HIGH AVAILABILITY) dos eventos enviados a um tópico. Se um tópico é configurado com um replication factor de 2, isso significa que duas cópias do mesmo dado serão mantidas em brokers diferentes, incluindo o dado “original”. Isso significa uma cópia adicional além dele. O mesmo ocorre para o replication factor de 3, onde são criadas 2 réplicas adicionais ao dado original, totalizando 3. **Fator de replicação de um tópico nunca deve exceder o número de brokers que compõem o cluster.**

![image](https://github.com/user-attachments/assets/88834bc6-11bf-4326-b974-1c844fcd5523)

* **Producers:**
Publicam eventos diretamente para um tópico específico dentro do Kafka
1. Limite mínimo de ACKs = 0 ~ Throughput ALto/ Menor confiabilidad de entrega
2. Batch Size: cantidad de eventos a guardar en memoria antes de enviar
3. Linger Time: tempo maximo para bufferizar os eventos guardados em memória antes de enviar o batch

* **Consumers e Consumer Groups:**
Lee registros en una o mas particiones. Se organizam em grupos chamados “consumer groups”, identificados nominalmente. Cada registro entregue em uma partição é entregue a um único consumidor dentro de cada “consumer group”.  **La escala horizontal de consumidores sempre será limitada ao número de partições disponíveis.**

### Rabbit MQ
RabbitMQ is a lightweight, open-source, and easy-to-deploy message broker that enables services and applications to communicate with each other. It supports multiple messaging protocols like AMQP (Advanced Message Queuing Protocol), and MQTT (MQ Telemetry Transport). STOMP (Simple (or Streaming) Text Orientated Messaging Protocol) and a few more.

### AWS SQS/SNS
[SNS](https://aws.amazon.com/sns/) and [SQS](https://aws.amazon.com/sqs/) represent two different ways of looking at distributed messaging.

SNS is highly focused on message delivery, offering a publish-subscribe model to quickly distribute a message to an array of clients (e.g., mobile devices, HTTPS endpoints, other AWS services).

SQS, by comparison, is focused on the successful delivery and processing of messages by individual clients.

### Kinesis

### Active MQ



![image](https://github.com/user-attachments/assets/849293ab-852b-4fa4-b404-7169826b1198)


### Tipos de evento en EDA
1. Event Notification(X_CHANGED_TO_Y)
 Notifica de forma simple que algo ocurrió
2. Event-Carried State Transfer. 
 Descreve um evento podendo carregar consigo um Payload (com informações relevantes ao acontecimento)
3. Delta
 Envía solo lo que alteró. 
Leer [CQRS](https://www.google.com/search?q=CQRS&oq=CQRS&gs_lcrp=EgZjaHJvbWUyDggAEEUYORhDGIAEGIoFMgwIARAAGEMYgAQYigUyDAgCEAAYQxiABBiKBTIMCAMQABhDGIAEGIoFMgcIBBAAGIAEMgcIBRAAGIAEMgcIBhAAGIAEMgwIBxAAGEMYgAQYigUyBwgIEAAYgAQyDAgJEAAYQxiABBiKBdIBCDE4OTVqMGo5qAIAsAIB&sourceid=chrome&ie=UTF-8)

Ambos os tipos podem carregar Headers, Metadados e Timestamps, etc,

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
### Rabbit MQ
### SQS

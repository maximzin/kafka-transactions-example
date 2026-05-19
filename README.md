## Пример работы микросервисов через Kafka

#### Предварительно нужно запустить кластер брокеров, подойдет:
```
https://github.com/maximzin/kafka-cluster-docker-example.git
```

#### В проекте реализованы:
- Продюсер: TransferService
- Потребители: DepositService, WithdrawalService
- Mock-сервис для отправки callback-ов от Потребителя: mockservice
- core с общими сущностями для проектов

#### В проекте использовались следующие технологии
- Транзакция через Kafka Transactions
- Транзакция через Kafka Transactions + Database Kafka Transactions (h2)

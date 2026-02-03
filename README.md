# dotnet10-worker-consumer-rabbitmq-exchange-fanout-otel-jaeger
Exemplo de Worker Service criando em .NET 10 que simula um Consumer do RabbitMQ baseado em uma queue vinculada a uma exchange do tipo Fan-out e com monitoramento via OpenTelemetry + Jaeger. Inclui script do Docker Compose para subida do ambiente de testes.

Producer utilizado nos testes: **https://github.com/renatogroffe/aspnetcore10-producer-rabbitmq-exchange-fanout-otel-jaeger**

Exemplo de telemetria gerada na comunicação entre essas 2 aplicações:

![Comunicação entre Producer e Consumer via RabbitMQ](img/grafana-otel-rabbitmq.png)
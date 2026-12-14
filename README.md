# bank-postman

Colección de Postman para probar las APIs del sistema bancario (Proyecto General).

## Contenido
- `collections/bank-system.postman_collection.json`: requests de customer, account, credit y transaction service.
- `environments/bank-local.postman_environment.json`: URLs locales de cada microservicio.

## Cómo usarla
1. En Postman: **Import** → selecciona los dos archivos.
2. Arriba a la derecha, activa el environment **bank-local**.
3. Levanta los servicios en este orden: config-server (8888), customer (8081), transaction (8084), account (8082), credit (8083).
4. Reemplaza los ids de ejemplo de las URLs por ids reales de tu base de datos.

## Variables
| Variable | Valor local |
|---|---|
| customerUrl | http://localhost:8081 |
| accountUrl | http://localhost:8082 |
| creditUrl | http://localhost:8083 |
| transactionUrl | http://localhost:8084 |

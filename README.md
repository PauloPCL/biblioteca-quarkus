# biblioteca-quarkus

API REST de biblioteca com Quarkus e PostgreSQL.

## Executar com Docker Compose

O Dockerfile da aplicação usa os artefatos produzidos pelo Maven. Gere-os antes
de iniciar os serviços:

```bash
./mvnw package
docker compose up --build
```

No Windows, use `mvnw.cmd package`. A API ficará disponível em
`http://localhost:8080` e o PostgreSQL na porta `5432`.

Para encerrar os serviços:

```bash
docker compose down
```

Os dados do banco permanecem no volume `postgres_data`. Para removê-los também,
execute `docker compose down -v`. As credenciais definidas no Compose são
somente para desenvolvimento local; altere-as antes de qualquer implantação.

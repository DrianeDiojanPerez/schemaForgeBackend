<p align="center"><img src="assets/banner.png" alt="schemaforge: the API behind the schema designer" width="100%"></p>

- [Run with Docker](#run-with-docker)
- [Run locally](#run-locally)
- [Test](#test)
- [Docs](#docs)

## Run with Docker

```
cp .env.example .env
just up
```

- API: http://localhost:3000
- API reference: http://localhost:3000/docs
- Mailpit inbox: http://localhost:8025

The seeded administrator is `admin@example.com`.

## Run locally

```
just setup
just run
```

`just setup` copies `.env` and starts postgres and mailpit. The build needs `protoc`, so install `protobuf-compiler` first.

## Test

```
just test
just test-all
```

`just test` needs nothing running. `just test-all` starts postgres and adds the database tests.

## Docs

- [How it is built](docs/how-it-is-built.md): the stack, the layout, the `package` folder and design notes
- [Endpoints](docs/endpoints.md): every HTTP route, the API reference and the Bruno collection
- [gRPC](docs/grpc.md): the services, who may call what, and reflection
- [Commands](docs/commands.md): `just`, running, and the Docker targets
- [Tests](docs/tests.md)
- [Migrations](docs/migrations.md)
- [Logging](docs/logging.md)
- [Deploying](docs/deploying.md): Fly.io

## Run on Windows (VS Code)

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (WSL 2 enabled)
- [Git](https://git-scm.com/download/win)
- [VS Code](https://code.visualstudio.com/)
- Only for running without Docker: Rust, `just` and `protoc`

### Option 1: Docker (recommended)
1. Start Docker Desktop and wait until it says it is running.
2. In VS Code: **File > Open Folder** and choose `schemaForgeBackend`.
3. Open the terminal (**Ctrl + `**) and run:
   ```powershell
   Copy-Item .env.example .env
   docker compose up --build
   ```
4. Open:
   - API: http://localhost:3000
   - API reference: http://localhost:3000/docs
   - Mailpit inbox: http://localhost:8025
5. Seeded admin account: `admin@example.com`

### Option 2: Run locally
```powershell
winget install Casey.Just
winget install Rustlang.Rustup
winget install protobuf
```
Close and reopen VS Code so the new commands are found, then:
```powershell
just setup
just run
```
`just setup` creates `.env` and starts Postgres and Mailpit (Docker is still needed for those).

### Run the tests
```powershell
just test
just test-all
```
`just test` needs nothing running. `just test-all` starts Postgres first.

### Troubleshooting
- **`docker` not recognised:** start Docker Desktop and reopen the terminal.
- **`protoc` not found:** download it from the protobuf GitHub releases and add its `bin` folder to PATH.
- **Port 3000 already in use:** stop the other program or change the port in `.env`.

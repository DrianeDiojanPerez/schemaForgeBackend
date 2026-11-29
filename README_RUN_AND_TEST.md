# SchemaForge backend: how to run and test it

CSE 593 Applied Project, Arizona State University
Driane Diojan Perez
Adviser: Dr. Hessam Sarjoughian

This is the API behind SchemaForge. It is written in Rust and answers over gRPC and HTTP. It stores its data in PostgreSQL.

## You may not need to run anything

The whole system is already running at https://schemaforge-app.fly.dev. Open it in Chrome or Edge, choose "Create an account", and you can use the tool with nothing installed.

Follow the steps below only if you want to run the code on your own computer.

## The code on GitHub

Both parts are on GitHub if you want to read the code there.

- Frontend: https://github.com/DrianeDiojanPerez/schemaForgeFrontend
- Backend: https://github.com/DrianeDiojanPerez/schemaForgeBackend

## Start this backend first

SchemaForge has two parts, in two folders.

| Part | Folder | What it does |
| --- | --- | --- |
| Backend | `schemaForgeBackend` (this one) | Checks the schema, writes the SQL, stores the data |
| Frontend | `schemaForgeFrontend` | The web page with the canvas |

The frontend cannot work without the backend. Start the backend, leave it running, then follow `README_RUN_AND_TEST.md` in the frontend folder.

## What to install

Only one thing is needed to run and test the backend:

- **Docker**, with Docker Compose. Docker Desktop on Windows or macOS includes both. On Linux, install Docker Engine and the Compose plugin.

Docker brings everything else: Rust, PostgreSQL and the mail catcher all run in containers. You do not have to install them.

## Run it

Open a terminal in this folder and run these three commands.

```
cp .env.example .env
docker network create schemaforge-bridge
docker compose --profile dev up --build
```

- The first command makes the settings file. Its default values work as they are. Sign in with Google is the one thing they leave off, so use an email and password.
- The second makes a Docker network that the setup expects. If it says the network already exists, that is fine.
- The third builds and starts the backend, PostgreSQL and a mail catcher.

The first build compiles the Rust code and can take 10 minutes or more. Later starts are fast.

The backend is ready when the log stops moving and shows that the server is listening. Leave this terminal open.

## Check that it is running

| What | Address |
| --- | --- |
| HTTP API | http://localhost:3000 |
| API reference, in a browser | http://localhost:3000/docs |
| gRPC, used by the frontend | `127.0.0.1:50051` |
| Mail catcher inbox | http://localhost:8025 |

Open http://localhost:3000/docs in a browser. If the API reference loads, the backend is running.

The mail catcher shows any email the backend sends, such as an invitation to a shared schema. No real email leaves your computer.

## Test it

Open a second terminal in this folder and run these two commands.

```
docker build --target test -t schemaforge-test .
docker run --rm schemaforge-test
```

The first builds a test image. It compiles the Rust code, so it takes several minutes the first time. The second runs the unit tests, the HTTP tests and the gRPC tests. It needs nothing else running.

The output has several lines that start with `test result: ok`, one for each group of tests. Every line should say `0 failed`. The largest group is 465 unit tests.

The 56 tests that need a real PostgreSQL database skip themselves in that run and are counted as passed. To run them for real, you need Rust on your computer (see the next section). With the backend from "Run it" still up, run:

```
TEST_DATABASE_URL="postgres://postgres:password@127.0.0.1:5432/schemaforge?sslmode=prefer" cargo test --all-targets
```

The backend has 662 tests in all.

## Stop it

Press Ctrl+C in the terminal where it is running, then:

```
docker compose --profile dev down
```

Add `-v` at the end to also delete the database and start clean next time.

## Running it without Docker for the backend itself

This is optional. It needs:

- **Rust**, the stable version, from https://rustup.rs
- **protoc**, the Protocol Buffers compiler. On Ubuntu or Debian: `sudo apt install protobuf-compiler`. On macOS: `brew install protobuf`.
- **Docker**, still, for PostgreSQL and the mail catcher.

```
cp .env.example .env
docker network create schemaforge-bridge
docker compose --profile dev up -d database mail
cargo run
```

`cargo test --all-targets` then runs the tests.

If you have the `just` command runner, `just up`, `just test` and `just test-all` do the same things in one word each. `just` is not required.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| `network schemaforge-bridge declared as external, but could not be found` | Run `docker network create schemaforge-bridge` |
| A port is already in use (3000, 50051, 5432, 8025 or 1025) | Stop the other program, or change `APP_PORT`, `GRPC_PORT` or `DB_PORT` in `.env` |
| The first build seems stuck | It is compiling Rust. Give it 10 minutes or more |
| The frontend says it cannot reach the backend | Check that this backend is still running and that port 50051 is open |

## More detail

`README.md` and the `docs` folder describe how the backend is built, every endpoint, the gRPC services, the migrations and deployment.

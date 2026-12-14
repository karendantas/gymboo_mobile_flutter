# Gymboo

Gymboo é um aplicativo mobile (Flutter) que gamifica a rotina de exercícios físicos por meio de um **pet virtual**. Ao registrar atividades e cumprir a meta semanal, o usuário ganha XP, o pet evolui e libera itens de customização.

O projeto tem dois repositórios:

| Parte | Repositório | Stack |
|---|---|---|
| **App mobile** (este repo) | [gymboo_mobile_flutter](https://github.com/karendantas/gymboo_mobile_flutter) | Flutter, Dart, Riverpod, Flame |
| **API / backend** | [gymboo-backend-javaspring-public](https://github.com/karendantas/gymboo-backend-javaspring-public) | Spring Boot (Java 21), PostgreSQL, JWT |

## Funcionalidades

- **Cadastro em 3 etapas (onboarding):** dados pessoais, dias de treino da semana e escolha do pet.
- **Login** por e-mail e senha ou com **Google**.
- **Atividades:** registrar, editar, excluir, listar e filtrar por categoria e período (cardio, musculação, flexibilidade, outro).
- **Meta semanal:** dias de treino escolhidos e progresso da semana.
- **Pet virtual:** vida, nível, XP por habilidade (força, resistência, flexibilidade), humor e histórico de eventos.
- **Guarda-roupa:** itens liberados ao subir de nível nas habilidades, que podem ser equipados.
- **Minigame de pular corda**, que usa o acelerômetro.
- **Ranking** dos pets.
- **Notificações push** (Firebase Cloud Messaging).
- **Widget na tela inicial** com o pet, integração com saúde (Health Connect) e termos de uso.
- Penalidade diária: o backend desconta vida do pet quando um dia de treino planejado passa sem atividade.

## Documentação

Os diagramas ficam em `docs/`.

### Arquitetura (C4)

![Diagrama C4](docs/c4.drawio.png)

O app Flutter conversa com a API por REST/JSON com JWT. A API valida o login Google, grava no PostgreSQL e envia notificações pelo Firebase.

### Casos de uso

![Casos de uso](docs/casos-de-uso.png)

### Modelo lógico

![Modelo lógico](docs/modelo-logico.png)

Todas as tabelas herdam `id`, `created_at` e `updated_at`. `ActivityCategory` e `SkillType` são enums, não tabelas.

## App (Flutter)

### Stack

- [Flutter](https://flutter.dev/) e [Dart](https://dart.dev/)
- [Riverpod](https://riverpod.dev/) para estado e [go_router](https://pub.dev/packages/go_router) para navegação
- [Dio](https://pub.dev/packages/dio) para HTTP, com token JWT guardado em `flutter_secure_storage`
- [Freezed](https://pub.dev/packages/freezed) e [json_serializable](https://pub.dev/packages/json_serializable) para modelos
- [Flame](https://pub.dev/packages/flame) para o pet e o minigame
- Firebase Messaging, Google Sign-In, Health, Home Widget e Sensors Plus

### Estrutura

Organização por features, cada uma dividida em `data`, `domain` e `presentation`:

```
lib/
├── core/            # rede (Dio), rotas, tema, storage seguro, push, saúde, áudio
├── features/
│   ├── auth/              # login, cadastro em 3 etapas, perfil
│   ├── activities/        # CRUD, filtros e missão diária
│   ├── goal/              # meta e progresso semanal
│   ├── home/
│   ├── virtual_pet/       # pet, habilidades, histórico, guarda-roupa
│   ├── jump_rope_minigame/
│   ├── ranking/
│   ├── notifications/
│   └── legal/             # termos de uso
├── shared/          # componentes visuais reutilizáveis (estilo retrô)
└── main.dart
```

### Rotas

`/onboarding`, `/login`, `/register`, `/register/goal`, `/register/pet`, `/home`, `/activities`, `/activities/new`, `/activities/:id/edit`, `/profile`, `/profile/edit`, `/pet`, `/pet/wardrobe`, `/jump-rope`, `/ranking`, `/terms`.

### Como rodar

Pré-requisitos: Flutter SDK (Dart `^3.12.2`) e o backend rodando (veja abaixo).

1. Crie um arquivo `.env` na raiz do app. Ele é carregado como asset e **não deve ser commitado**:
   ```
   API_URL=http://10.0.2.2:8080
   ```
   Sem `API_URL`, o app usa `http://10.0.2.2:8080` no emulador Android e `http://localhost:8080` nas demais plataformas. Em aparelho físico, use o IP da máquina na rede local.
2. Instale as dependências e gere os modelos:
   ```bash
   flutter pub get
   dart run build_runner build --delete-conflicting-outputs
   ```
   Durante o desenvolvimento, `dart run build_runner watch --delete-conflicting-outputs` regenera a cada alteração.
3. Rode o app:
   ```bash
   flutter run
   ```

## Backend (Spring Boot)

### Stack

- Java 21, Spring Boot, Spring Security (resource server JWT HS256), JPA/Hibernate
- PostgreSQL com migrations Flyway (`ddl-auto=validate`)
- Login por senha (BCrypt) e por ID Token do Google
- Firebase Admin SDK para push
- Swagger em `/swagger-ui.html`
- Docker, Docker Compose e Caddy (HTTPS) para deploy

### Endpoints principais

| Recurso | Rotas |
|---|---|
| Auth | `POST /api/auth/register`, `/login`, `/google` |
| Usuário | `GET/PUT/DELETE /api/users/me`, `GET /api/users/me/weekly-progress`, `PUT /api/users/me/device-token` |
| Atividades | `POST/GET /api/activities`, `GET/PUT/DELETE /api/activities/{id}`, `GET /api/activities/search` |
| Metas | `GET/PUT /api/goals` |
| Pet | `GET /api/pet`, `PATCH /api/pet/edit`, `POST /api/pet/interactions`, `GET /api/pet/logs` |
| Recompensas | `GET /api/rewards`, `POST /api/rewards/{code}/equip`, `/unequip` |
| Ranking | `GET /api/ranking` |
| Notificações | `GET /api/notifications`, `PUT /api/notifications/{id}/read` |
| Outros | `GET /health`, `/api/legal/{document}` |

### Como rodar

1. No repositório do backend, copie `.env.example` para `.env` e preencha:
   - `JWT_SECRET`: obrigatório, com pelo menos 32 caracteres. Gere com `openssl rand -base64 48`.
   - `DB_PASSWORD` e demais variáveis do banco.
   - `GOOGLE_CLIENT_IDS`: client IDs aceitos no login Google (Android, iOS e Web), separados por vírgula.
2. Coloque o `firebase-service-account.json` em `src/main/resources/` (arquivo ignorado pelo Git).
3. Suba com Docker:
   ```bash
   docker compose -f docker-compose.full.yml --env-file .env up --build
   ```
   A API fica em `http://localhost:8080`. Em produção, use `docker-compose.prod.yml`, que expõe só o Caddy.

Mais detalhes na `GUIA-DO-PROJETO.md` do repositório do backend.

## Autora

Karen Dantas
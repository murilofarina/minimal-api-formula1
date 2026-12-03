# Formula 1 Minimal API with Fastify

This project was created to study the concept of **Minimal APIs** in practice using Node.js, TypeScript, and Fastify.

The application is a simple API for querying Formula 1 teams and drivers. The data is stored in memory and does not use a database.

## Technologies

- Node.js
- TypeScript
- Fastify
- @fastify/cors
- tsx
- tsup

## Features

- Formula 1 team listing
- Formula 1 driver listing
- Search for a driver by ID
- `404` response when a driver is not found
- CORS configuration
- Fastify logger enabled

## Prerequisites

- Node.js
- npm

## Installation

Clone the repository and install the dependencies:

```bash
npm install
```

## Running the project

To start in development mode:

```bash
npm run start:dev
```

To start with automatic reload:

```bash
npm run start:watch
```

The API will be available at:

```text
http://localhost:3636
```

## Endpoints

### List teams

```http
GET /teams
```

Example:

```bash
curl http://localhost:3636/teams
```

### List drivers

```http
GET /drivers
```

Example:

```bash
curl http://localhost:3636/drivers
```

### Find a driver by ID

```http
GET /drivers/:id
```

Example:

```bash
curl http://localhost:3636/drivers/1
```

Response when the driver exists:

```json
{
  "driver": {
    "id": 1,
    "name": "Lando Norris",
    "team": "McLaren"
  }
}
```

Response when the driver does not exist:

```json
{
  "message": "Driver not Found"
}
```

## Project structure

```text
.
├── src/
│   └── server.ts
├── package.json
├── tsconfig.json
└── README.MD
```

## Project goal

This project is part of practical Node.js API studies. It demonstrates how to create a simple HTTP server with Fastify, register routes, and handle parameters, responses, and errors without the complexity of a more robust framework or database.
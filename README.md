# PetStore API Tests

Suíte automatizada de testes de API para o módulo **`pet`** da [Swagger PetStore v2](https://petstore.swagger.io/#/), feita com **Postman** e executada via **Newman**.

Alunos: Ray Dias

## Estrutura

```text
├── postman/
│   ├── petstore.collection.json
│   ├── petstore.environment.json
│   └── data/
│       └── pets-boundary.json
├── docs/
│   └── test-cases.md
├── package.json
└── README.md
```

Os detalhes de cada caso de teste (endpoints, payloads, asserções e divergências) estão em [`docs/test-cases.md`](docs/test-cases.md).

## Como executar

```bash
# Instalar dependências
npm install -D newman newman-reporter-htmlextra

# Rodar toda a suíte (testes principais + lote data-driven)
npm test
```

Para rodar separadamente:

```bash
npm run test:core
npm run test:boundary
```

Os relatórios HTML são gerados em `reports/`.

## Resultados da execução

Execução realizada via `npm test` em **17/12/2026** contra `https://petstore.swagger.io/v2`:

| Suíte | Iterações | Requisições | Asserções | Falhas | Duração | Tempo médio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `test:core` | 1 | 14 | 25 | 0 | 5.6s | 327ms |
| `test:boundary` | 5 | 20 | 40 | 0 | 6.8s | 261ms |
| **Total** | **6** | **34** | **65** | **0** | **12.4s** | — |

### Divergências observadas na API pública

Durante os testes, alguns comportamentos diferiram da especificação Swagger (registrados via `console.warn` na execução):

- **CT08:** `GET /pet/findByStatus?status=invalid_status` retornou `200 OK` com array vazio `[]`.
- **CT09:** `POST /pet` com `{}` retornou `200 OK` (ID `9223372036854775807`, removido em seguida via `DELETE`).
- **CT09b:** `POST /pet` com JSON malformado retornou `500 Server Error` em vez de `400 Bad Request`.

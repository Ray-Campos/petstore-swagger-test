# Documentação dos Casos de Teste — Módulo `pet` (Swagger PetStore v2)

- **URL base**: `https://petstore.swagger.io/v2`
- **Especificação**: `https://petstore.swagger.io/#/`
- **Estratégia de isolamento**: geração dinâmica de IDs numéricos no script de pré-request (`Date.now() * 100 + Math.floor(Math.random() * 90 + 10)`) e limpeza automática via `DELETE /pet/{petId}` para evitar conflitos no ambiente público compartilhado.

## Matriz de Casos de Teste

| ID | Pasta | Objetivo | Método e Endpoint | Pré-condições | Payload / Parâmetros | Resultado Esperado e Asserções |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CT01 | 01 - Success Flow | Criar novo pet válido | `POST /pet` | Nenhuma | JSON completo com `id` dinâmico, `category`, `name: "Rex"`, `photoUrls`, `tags`, `status: "available"` | HTTP `200`, `Content-Type` JSON, tempo `< 5000ms`, campos devolvidos iguais aos enviados |
| CT02 | 01 - Success Flow | Consultar pet criado por ID | `GET /pet/{petId}` | CT01 executado | `petId` salvo em variável de collection | HTTP `200`, `id`, `name` e `status` correspondem ao registro criado |
| CT03 | 01 - Success Flow | Atualizar dados do pet existente | `PUT /pet` | CT01 executado | Mesmo `petId`, `name: "Rex Updated"`, `status: "pending"`, nova tag/imagem | HTTP `200`, resposta reflete os valores atualizados |
| CT04 | 01 - Success Flow | Listar pets por status válido | `GET /pet/findByStatus` | Nenhuma | Query `status=available` | HTTP `200`, retorno é array não vazio e todos os itens possuem `status === "available"` |
| CT05 | 01 - Success Flow | Excluir pet criado | `DELETE /pet/{petId}` | CT01 executado | Header `api_key: special-key` e `petId` | HTTP `200`, `message` contém o `petId` excluído |
| CT05b | 01 - Success Flow | Confirmar exclusão do pet | `GET /pet/{petId}` | CT05 executado | `petId` excluído | HTTP `404` e `message === "Pet not found"` |
| CT06 | 02 - Error Cases | Buscar pet inexistente | `GET /pet/{nonExistentPetId}` | Nenhuma | `nonExistentPetId = 999999999999999` | HTTP `404`, `type === "error"` e `message === "Pet not found"` |
| CT07 | 02 - Error Cases | Buscar pet com ID não numérico | `GET /pet/abc` | Nenhuma | Path param `abc` | HTTP `400` ou `404` com campo `message` não vazio |
| CT08 | 02 - Error Cases | Filtrar por status inválido | `GET /pet/findByStatus` | Nenhuma | Query `status=invalid_status` | HTTP `400` (spec Swagger) ou HTTP `200` com array vazio `[]` (comportamento real da API pública) |
| CT09 | 02 - Error Cases | Enviar payload vazio (sem obrigatórios) | `POST /pet` | Nenhuma | Body `{}` | HTTP `400`/`405` (spec Swagger) ou HTTP `200` (comportamento real); se `200`, registro é removido em seguida |
| CT09b | 02 - Error Cases | Enviar JSON malformado | `POST /pet` | Nenhuma | Body bruto `{"name": "broken` | HTTP `400` (rejeição de sintaxe inválida) |
| CT11 | 03 - Edge Cases | Criar pet com nome longo, acentos e símbolos | `POST /pet` | Nenhuma | `name` com ~193 caracteres contendo acentos, aspas, `&` e `#` | HTTP `200` e preservação íntegra da string `name` retornada |
| CT11b | 03 - Edge Cases | Limpar pet de caso de limite | `DELETE /pet/{edgePetId}` | CT11 executado | Header `api_key: special-key` e `edgePetId` | HTTP `200` |
| CT10a | 04 - Boundary Batch | Criar pet em lote (data-driven) | `POST /pet` | Arquivo `pets-boundary.json` | Iteração com nome de 1 char, acentos, hífen, símbolos e status variados | HTTP `200` com `id`, `name` e `status` da iteração atual |
| CT10b | 04 - Boundary Batch | Consultar pet da iteração | `GET /pet/{batchPetId}` | CT10a executado | `batchPetId` da iteração | HTTP `200` com campos iguais aos criados |
| CT10c | 04 - Boundary Batch | Atualizar pet da iteração | `PUT /pet` | CT10a executado | `updatedName` e `updatedStatus` da iteração | HTTP `200` com campos atualizados |
| CT10d | 04 - Boundary Batch | Excluir pet da iteração | `DELETE /pet/{batchPetId}` | CT10a executado | Header `api_key: special-key` e `batchPetId` | HTTP `200` com `message` igual ao `batchPetId` |

## Achados e Divergências Observadas (Swagger vs. API Pública)

Na instância pública `https://petstore.swagger.io/v2`, alguns comportamentos divergem da especificação Swagger documentada. Os testes registram aviso no console (`console.warn`) sem gerar falsos negativos ao rodar a suíte:

1. **`GET /pet/findByStatus?status=invalid_status` (CT08)**: a especificação descreve erro `400 Invalid status value`, mas a API pública costuma responder `200 OK` com array vazio `[]`.
2. **`POST /pet` com `{}` (CT09)**: a especificação indica `405 Invalid input`, mas a API pública aceita o objeto vazio com `200 OK` e gera um ID automaticamente. Por isso, o script dispara um `DELETE` de limpeza quando recebe `200`.
3. **`GET /pet/abc` (CT07)**: a API pública retorna `404` com erro de conversão numérica em Java em vez de `400 Bad Request`.
4. **`POST /pet` com JSON malformado (CT09b)**: esperado `400 Bad Request`, mas a instância pública retornou `500 Server Error` por falha não tratada no parser JSON do servidor.
5. **`POST /pet` com `{}` gera ID acima de `Number.MAX_SAFE_INTEGER` (CT09)**: o ID retornado pela API pública excede a precisão inteira segura do JavaScript (`float64`), exigindo extração textual via regex em `pm.response.text()` antes de disparar o `DELETE` de limpeza.

*Observação:* os endpoints `POST /pet/{petId}` (form-urlencoded) e `POST /pet/{petId}/uploadImage` (multipart) ficaram fora do escopo inicial para manter o foco nos contratos JSON principais.
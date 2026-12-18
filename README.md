# dynamodb-typescript-example

DynamoDB table design in TypeScript (AWS SDK v3) for an events-ticketing model with four tables: Admissions, Tickets, OrderItem and Sections.

- `repositories/`: a table-creation script per entity, and a repository for admissions.
- `db/`: the shared DynamoDB client, pointed at DynamoDB Local.
- `app.ts`: lists the existing tables and creates whichever are missing.

```sh
docker run -p 8000:8000 amazon/dynamodb-local     # DynamoDB Local
npm install
npx tsx app.ts
```

# Commands — OmniChat Web site Rebrand and Revamp

## Backend

```bash
npm install
npm run dev
npm run test
npm run coverage
npm run build
npx prisma migrate deploy
npx prisma migrate dev --name [migration-name]
npm run lint
```

## Frontend

```bash
npm install
npm run dev
npm run test
npm run coverage
npm run build
npm run lint
npx playwright test
npx playwright test --headed
```

## Docker

```bash
docker-compose up
docker-compose up --build
docker-compose up [service-name]
docker-compose down
docker-compose logs -f [service-name]
docker build -t omnichat-v9-[service]:latest -f [Service].Dockerfile .
```

## Database

```bash
psql -h localhost -p 5432 -U postgres -d omnichat_v8
npx prisma db seed
npx prisma migrate reset
```

## Deployment

```bash
# dev     → push to `develop`          (CI/CD auto-triggers)
# staging → push to `release/*`        (CI/CD auto-triggers)
# prod    → merge PR to `main`         (CI/CD auto-triggers)
```

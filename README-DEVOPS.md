# FoodResq - DevOps local

Acest document descrie mediul local containerizat pentru FoodResq.

## Servicii

- `backend`: API Java/Spring Boot, port local `8081`, port intern `8080`
- `frontend`: aplicatie Next.js SSR, port local `8080`, port intern `3000`
- `revproxy`: Nginx reverse proxy, port local `80`

## Frontend Next.js

Informatii primite de la echipa frontend pentru varianta deployata:

- instalare: `npm install`
- build: `npm run build`
- start productie: `npm run start`
- port intern container: `3000`
- variabila necesara in codul frontend real: `NEXT_PUBLIC_API_BASE_URL=https://foodresq-backend.onrender.com`
- tip rulare: Next.js SSR/Standard, nu static export
- folder build: `.next`
- runtime necesar: `.next`, `node_modules`, `public`
- imagine recomandata: `node:20-alpine`

Din acest motiv, `frontend.Dockerfile` ruleaza frontendul ca proces Node.js pe portul intern `3000`, iar Nginx actioneaza ca reverse proxy.

Variabila `NEXT_PUBLIC_API_BASE_URL` este pusa atat ca build argument, cat si ca environment variable in `podman-compose.yml`, deoarece variabilele `NEXT_PUBLIC_` sunt incluse in buildul client-side Next.js.

## Pornire

Backendul foloseste Neon PostgreSQL. Inainte de pornire, creeaza local un fisier `.env` pornind de la `.env.example` si completeaza credentialele Neon reale. Fisierul `.env` nu trebuie urcat in GitHub.

Din radacina proiectului:

```powershell
podman-compose up --build
```

Aplicatia ar trebui sa fie disponibila la:

- frontend direct: `http://localhost:8080`
- reverse proxy: `http://localhost`
- backend direct: `http://localhost:8081`

## Oprire

```powershell
podman-compose down
```

## Backend Spring Boot

Informatii gasite in repository-ul backend:

- tehnologie: Java 17 / Spring Boot
- build container: `./mvnw clean package -DskipTests`
- runtime: `java -jar app.jar`
- port intern: `8080`
- variabila port: `PORT=8080`
- Swagger UI: `http://localhost:8081/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8081/v3/api-docs`

Variabile folosite in `podman-compose.yml`, citite din `.env`:

- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `APP_JWT_SECRET=...`
- `APP_JWT_EXPIRATION_MS=86400000`
- `CORS_ALLOWED_ORIGINS=http://localhost,http://localhost:8080,http://localhost:3000,https://foodresq-rouge.vercel.app`
- `PORT=8080`

## Confirmari backend

- baza de date ramane Neon PostgreSQL
- backendul asculta pe `0.0.0.0:${PORT}`, iar local folosim `PORT=8080`
- nu exista endpoint de healthcheck momentan; verificarea se face prin Swagger UI sau OpenAPI JSON
- Redis nu este folosit in arhitectura curenta, deci nu este pornit in setupul principal

## Observatii

Containerul backend a fost ajustat pentru repository-ul real Spring Boot. Pentru ca buildul sa functioneze, codul backend real trebuie sa fie in folderul `backend/`, iar codul frontend real Next.js trebuie sa fie in folderul `frontend/`.

Backendul ramane conectat la Neon PostgreSQL, conform confirmarii echipei backend. Din acest motiv, setupul principal nu mai porneste o baza PostGIS locala.

Exista o diferenta intre frontendul local si raspunsul primit de la echipa frontend: local pare Vite/React, iar echipa a descris Next.js SSR. Configuratia principala este setata pentru Next.js, conform confirmarii echipei. Pentru vechiul frontend Vite/React exista fisierul de referinta `containers/frontend-vite.Containerfile`.

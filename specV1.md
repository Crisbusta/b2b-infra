# Industrial B2B Marketplace – RFQ Platform  
## Technical Specification v0 (Mock-First, Docker-Ready)

---

# 1. Objetivo de esta fase (v0)

Construir una primera versión funcional del marketplace B2B industrial enfocada en RFQs (Request For Quotation), utilizando:

- Backend en Go
- Frontend en React + TypeScript
- Datos mock en memoria (sin DB persistente)
- Docker Compose para levantar todo fácilmente
- Modelo de dominio sólido desde el día 1

Esta fase NO busca:
- Escalabilidad enterprise
- Microservicios distribuidos
- Pagos online
- Integraciones ERP
- Infraestructura compleja

Esta fase busca:
- Tener un sistema real ejecutándose
- Validar el modelo de RFQ + Quote
- Validar UX de comparación técnica
- Tener contratos API bien definidos
- Estar listos para conectar Postgres en v1 sin refactor grande

---

# 2. Arquitectura General (v0)

## 2.1 Enfoque

- Monolito modular en Go
- Store abstracta (interface)
- Implementación InMemory (mock)
- Frontend desacoplado consumiendo API REST
- Multi-tenant lógico por `companyId`
- Autenticación mockeada vía headers

---

## 2.2 Estructura del Monorepo


industrial-b2b-marketplace/
docker-compose.yml
README.md

backend/
Dockerfile
go.mod
cmd/api/main.go

internal/
  http/
    router.go
    middleware/
      auth_mock.go
      tenant_mock.go
    handlers/
      health.go
      templates.go
      companies.go
      rfqs.go
      quotes.go

  domain/
    company.go
    user.go
    template.go
    rfq.go
    quote.go

  store/
    store.go
    inmemory/
      store.go
      seed.go

api/
  openapi.yaml

frontend/
Dockerfile
package.json
vite.config.ts
tsconfig.json
src/
main.tsx
App.tsx
api/
client.ts
types/
dto.ts
pages/
LoginMock.tsx
Dashboard.tsx
RFQList.tsx
RFQCreate.tsx
RFQDetail.tsx
QuoteCreate.tsx
components/
Layout.tsx
RFQCompareTable.tsx


---

# 3. Docker Compose

## 3.1 Servicios

### api
- Puerto: 8080
- Lenguaje: Go
- Exposición: http://localhost:8080

### web
- Puerto: 3000
- React + Vite
- Exposición: http://localhost:3000

### db (no utilizada aún)
- Postgres
- Puerto: 5432
- Lista para v1

---

## 3.2 docker-compose.yml (conceptual)

Servicios:

- api
  - build: ./backend
  - ports: 8080:8080
  - environment:
    - APP_ENV=development

- web
  - build: ./frontend
  - ports: 3000:3000
  - depends_on:
    - api

- db
  - image: postgres:15
  - ports: 5432:5432
  - environment:
    - POSTGRES_USER=marketplace
    - POSTGRES_PASSWORD=marketplace
    - POSTGRES_DB=marketplace

Comando único para levantar todo:


docker compose up --build


---

# 4. Dominio del Negocio

---

# 4.1 Company

Representa empresa compradora o proveedora.

Campos:

- id (string)
- name (string)
- type (buyer | supplier)
- createdAt (time)

---

# 4.2 User (mock)

No hay autenticación real aún.

Campos:

- id (string)
- companyId (string)
- email (string)
- role (company_admin | buyer_user | supplier_user)

Autenticación mock se hará vía headers:

- X-Tenant-Company-Id
- X-Mock-User-Role

---

# 4.3 Template (Categoría Técnica)

Define estructura técnica obligatoria para una categoría.

Ejemplo categoría:
pipe_pead_thermofusion

Campos:

- id (string)
- categoryKey (string)
- name (string)
- attributes ([]TemplateAttribute)

---

## TemplateAttribute

Campos:

- key (string)
- label (string)
- type (enum | number | string | boolean)
- required (boolean)
- unit (string opcional)
- enumValues ([]string opcional)
- min (number opcional)
- max (number opcional)

---

# 4.4 RFQ

Representa solicitud de cotización.

Campos:

- id (string)
- buyerCompanyId (string)
- title (string)
- categoryKey (string)
- status (draft | published | closed | awarded)
- invitedSupplierCompanyIds ([]string)
- createdAt (time)

---

# 4.5 RFQItem

Campos:

- id (string)
- rfqId (string)
- lineNumber (number)
- quantity (number)
- unit (string)
- spec (map[string]interface{})

spec debe cumplir con el template.

---

# 4.6 Quote

Campos:

- id (string)
- rfqId (string)
- supplierCompanyId (string)
- status (submitted | withdrawn)
- createdAt (time)

---

# 4.7 QuoteItem

Campos:

- id (string)
- quoteId (string)
- rfqItemId (string)
- confirmedSpec (map[string]interface{})
- unitPrice (number)
- currency (string)
- leadTimeDays (number)

---

# 5. Store Abstraction

Definir interface Store:

Métodos mínimos:

- ListCompanies()
- GetCompany(id)

- ListTemplates()
- GetTemplate(categoryKey)

- CreateRFQ(rfq)
- GetRFQ(id)
- ListRFQsByCompany(companyId)
- PublishRFQ(id)
- CloseRFQ(id)

- CreateQuote(quote)
- ListQuotesByRFQ(rfqId)
- GetQuote(id)

Implementación v0:
- internal/store/inmemory

Datos viven en mapas en memoria.

---

# 6. Validaciones Backend (obligatorias en v0)

- categoryKey debe existir en templates
- spec debe contener todos los attributes required
- tipos deben coincidir
- invitedSupplierCompanyIds deben existir y ser suppliers
- solo buyer puede crear RFQ
- solo supplier invitado puede cotizar
- RFQ debe estar en estado published para recibir cotizaciones
- no se puede publicar RFQ sin items

---

# 7. API REST v1

Base path: /api/v1

Headers obligatorios:

- X-Tenant-Company-Id
- X-Mock-User-Role

---

## 7.1 Health

GET /api/v1/health

Response:

{
"status": "ok"
}


---

## 7.2 Templates

GET /api/v1/templates

GET /api/v1/templates/{categoryKey}

---

## 7.3 Companies

GET /api/v1/companies?type=buyer|supplier

---

## 7.4 RFQs

GET /api/v1/rfqs

POST /api/v1/rfqs

GET /api/v1/rfqs/{id}

POST /api/v1/rfqs/{id}/publish

POST /api/v1/rfqs/{id}/close

---

### Body POST /rfqs


{
"title": "Tubería PEAD Proyecto X",
"categoryKey": "pipe_pead_thermofusion",
"invitedSupplierCompanyIds": ["sup-1"],
"items": [
{
"lineNumber": 1,
"quantity": 100,
"unit": "m",
"spec": {
"material": "PE100",
"diameter_mm": 110,
"sdr": 11,
"pressure_pn": "PN16",
"standard": "ISO 4427"
}
}
]
}


---

## 7.5 Quotes

GET /api/v1/rfqs/{id}/quotes

POST /api/v1/rfqs/{id}/quotes

GET /api/v1/quotes/{id}

---

### Body POST /quotes


{
"items": [
{
"rfqItemId": "rfqitem-1",
"confirmedSpec": {
"material": "PE100",
"diameter_mm": 110,
"sdr": 11,
"pressure_pn": "PN16",
"standard": "ISO 4427"
},
"unitPrice": 12000,
"currency": "CLP",
"leadTimeDays": 7
}
]
}


---

# 8. Frontend (React + Vite + TS)

---

# 8.1 Pantallas mínimas

1. LoginMock
   - Seleccionar empresa
   - Seleccionar rol
   - Guardar en localStorage

2. Dashboard
   - Acceso a:
     - Crear RFQ (buyer)
     - Ver RFQs invitadas (supplier)

3. RFQList
   - Tabla simple
   - Estado
   - Acciones

4. RFQCreate
   - Selección de template
   - Form dinámico por attributes
   - Agregar múltiples items
   - Invitar suppliers

5. RFQDetail
   - Detalle
   - Lista de cotizaciones
   - Botón comparar

6. QuoteCreate
   - Responder cada item
   - Precio
   - Lead time

---

# 8.2 RFQCompareTable

Tabla:

Filas:
- RFQItems

Columnas:
- Cada proveedor que cotizó

Celda:
- Precio
- LeadTime
- Indicador si confirmedSpec != spec

---

# 9. Seed Data Inicial

Al iniciar backend:

Crear:

- 1 buyer company
- 2 supplier companies
- 1 template pipe_pead_thermofusion
- 1 RFQ publicada
- 1 cotización existente

Así el sistema siempre tiene algo visible.

---

# 10. Multi-Tenancy v0

Lógica simple:

Cada request debe incluir:

X-Tenant-Company-Id

Handlers deben:

- Filtrar RFQs por buyerCompanyId
- Permitir suppliers solo si están invitados
- Filtrar quotes por supplierCompanyId cuando corresponda

No usar DB separadas.
No usar schemas separados.
Todo es lógico.

---

# 11. Done Criteria v0

Sistema se considera listo cuando:

- docker compose up --build levanta API y Web
- Buyer puede:
  - Crear RFQ
  - Publicarla
  - Ver cotizaciones
  - Comparar
- Supplier puede:
  - Ver RFQs donde fue invitado
  - Crear cotización
- Validaciones funcionan
- No hay lógica hardcodeada por cliente

---

# 12. Próxima Evolución (v1)

- Reemplazar InMemoryStore por PostgresStore
- Agregar migraciones
- Agregar autenticación real (JWT)
- Persistencia real
- Estados de aprobación
- Auditoría básica

---

# 13. Restricciones de Diseño

- No usar microservicios aún
- No usar event-driven aún
- No usar ORMs complejos inicialmente
- No meter lógica por cliente
- No agregar verticales adicionales aún

---

# 14. Filosofía de esta fase

- Modelo correcto > infraestructura compleja
- Validaciones estrictas > flexibilidad descontrolada
- UX funcional > diseño bonito
- Modular desde el inicio
- Preparado para evolucionar

---

FIN DE ESPECIFICACIÓN v0
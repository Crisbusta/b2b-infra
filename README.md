# Marketplace B2B Industrial — RFQ Platform v0

Sistema de Request For Quotation (RFQ) para mercado industrial B2B.

## Stack

- **Backend**: Go 1.22 — `net/http` stdlib con routing nativo
- **Frontend**: React 18 + Vite 5 + TypeScript + React Router v6
- **Store**: InMemory (listo para migrar a Postgres en v1)
- **Infra**: Docker Compose

## Levantar el proyecto

```bash
docker compose up --build
```

- API: http://localhost:8080
- Frontend: http://localhost:3000
- Postgres: localhost:5432 (usuario: marketplace / contraseña: marketplace)

## Verificación rápida

```bash
# Health check
curl http://localhost:8080/api/v1/health

# Listar empresas
curl -H "X-Tenant-Company-Id: buyer-1" \
     -H "X-Mock-User-Role: buyer_user" \
     http://localhost:8080/api/v1/companies

# Listar templates
curl -H "X-Tenant-Company-Id: buyer-1" \
     -H "X-Mock-User-Role: buyer_user" \
     http://localhost:8080/api/v1/templates

# Ver RFQ seed
curl -H "X-Tenant-Company-Id: buyer-1" \
     -H "X-Mock-User-Role: buyer_user" \
     http://localhost:8080/api/v1/rfqs

# Ver cotización seed
curl -H "X-Tenant-Company-Id: buyer-1" \
     -H "X-Mock-User-Role: buyer_user" \
     http://localhost:8080/api/v1/rfqs/rfq-seed-1/quotes
```

## Flujo Buyer

1. Abrir http://localhost:3000
2. Login → Constructora Norte (buyer) + buyer_user
3. Dashboard → Nueva RFQ
4. Seleccionar template `pipe_pead_thermofusion`
5. Agregar ítems con specs técnicas
6. Invitar proveedores
7. Guardar y publicar
8. Ver RFQs → Ver detalle → comparar cotizaciones

## Flujo Supplier

1. Login → Proveedora Aceros (supplier) + supplier_user
2. Ver RFQs invitadas
3. Abrir RFQ → Cotizar
4. Completar precios y lead times → Enviar

## Datos seed

Al iniciar el backend, se crean automáticamente:

| Empresa | ID | Tipo |
|---|---|---|
| Constructora Norte | buyer-1 | buyer |
| Proveedora Aceros | sup-1 | supplier |
| Tuberías del Sur | sup-2 | supplier |

- **Template**: `pipe_pead_thermofusion` — Tubería PEAD Termofusión
- **RFQ seed**: `rfq-seed-1` — Publicada, invita a sup-1, 1 ítem (500m PE100 DN110)
- **Quote seed**: `quote-seed-1` — Cotización de sup-1 a 11.500 CLP/m, 7 días

## API REST

```
GET  /api/v1/health
GET  /api/v1/companies?type=buyer|supplier
GET  /api/v1/templates
GET  /api/v1/templates/{categoryKey}
GET  /api/v1/rfqs
POST /api/v1/rfqs
GET  /api/v1/rfqs/{id}
POST /api/v1/rfqs/{id}/publish
POST /api/v1/rfqs/{id}/close
GET  /api/v1/rfqs/{id}/quotes
POST /api/v1/rfqs/{id}/quotes
GET  /api/v1/quotes/{id}
```

Headers requeridos (excepto /health):
- `X-Tenant-Company-Id`: ID de la empresa
- `X-Mock-User-Role`: `buyer_user` | `supplier_user` | `company_admin`

## Estructura

```
marketplace-b2b/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── go.mod
│   ├── cmd/api/main.go
│   └── internal/
│       ├── domain/          # modelos de negocio
│       ├── store/           # interface + implementación InMemory
│       └── http/            # router, middleware, handlers
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── api/client.ts    # fetch wrappers
        ├── types/dto.ts     # tipos alineados con API
        ├── pages/           # LoginMock, Dashboard, RFQList, RFQCreate, RFQDetail, QuoteCreate
        └── components/      # Layout, RFQCompareTable
```

## Próximos pasos (v1)

- Reemplazar InMemoryStore por PostgresStore
- Migraciones con `golang-migrate`
- Autenticación real (JWT)
- Estados de aprobación y auditoría

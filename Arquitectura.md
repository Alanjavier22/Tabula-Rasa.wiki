# Arquitectura

Tabula Rasa es una aplicación local-first separada en un frontend React/Vite y un backend FastAPI que persiste la información en SQLite.

## Flujo principal

```text
Usuario
  -> Frontend React/Vite
      -> API FastAPI
          -> Servicios de dominio
              -> SQLAlchemy / SQLite

Frontend React/Vite
  -> IndexedDB para estado local auxiliar
  -> Gemini únicamente cuando el usuario habilita funciones de IA
```

## Backend

- `backend/main.py` expone la aplicación FastAPI.
- `backend/app/api/` contiene los endpoints.
- `backend/app/services/` concentra reglas financieras, importación y agentes de IA.
- `backend/app/models/` define los modelos SQLAlchemy.
- `backend/alembic/` contiene las migraciones versionadas.

## Frontend

- `frontend/src/pages/` contiene las vistas de negocio.
- `frontend/src/components/` contiene componentes reutilizables.
- `frontend/src/services/` centraliza el acceso a la API y sincronización local.
- Vite construye el artefacto de producción; GitHub Actions valida lint y build.

## IA y privacidad

La IA es opcional. CI define `AI_ENABLED=false` y no necesita la clave de Gemini. Los datos financieros, la base SQLite y los respaldos deben permanecer en la máquina host. Antes de cualquier integración externa se debe revisar el saneamiento de datos en `privacy.py`.

## Restricciones actuales

- La aplicación está limitada a la máquina host.
- QR y vinculación multidispositivo no forman parte de la fase actual.
- GitHub se utiliza para código, documentación, issues, CI y releases; nunca para respaldos financieros.
# Laboratorio 05 · Guardarail

## Requisitos

Node.js 18 o superior
Una clave de API compatible con OpenAI
Instalación
bash
npm install
Configuración del .env

Crea un archivo .env en la raíz del proyecto:

env

```
OPENAI_BASE_URL=la_ulr
OPENAI_API_KEY=tu_clave_aqui
MODELO=fast
```

Variable Obligatoria Descripción
OPENAI_API_KEY Sí Clave de la API. No aparece en el código.
MODELO No Modelo que se usa. Por defecto: fast.
OPENAI_BASE_URL URL del proveedor

### Uso

```bash
npx tsx src/index.ts
```

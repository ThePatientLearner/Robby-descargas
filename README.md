# Robby · descargas

Instalables de Robby, uno por versión. Aquí no hay código.

Cada versión trae `latest.json` (versión, notas y huella SHA-256 de cada instalable) firmado en `latest.json.sig` con la clave Ed25519 de quien publica. Las apps instaladas solo aceptan versiones mayores con firma y huella válidas.

Para publicar: `npm run publicar -- X.Y.Z --notas "…"` en el Mac que firma.

# Verifica IA

Aplicación web pública para examinar señales de procedencia y metadatos en imágenes, videos, presentaciones y documentos.

## Alcance del MVP
- Interfaz adaptable a móvil y escritorio.
- Archivos: JPG, PNG, WEBP, GIF, MP4, MOV, WEBM, PDF, PPTX y DOCX.
- Hash SHA-256.
- Inspección de metadatos de imagen, PDF y archivos Office.
- Lectura de datos técnicos de video con ffprobe.
- Consulta opcional a OpenAI Content Provenance API para imágenes y PDF.
- Resultados separados entre señales verificadas, indicios y análisis inconclusos.

## Limitaciones
No es un detector universal ni una certificación forense. La ausencia de señales no demuestra origen humano. Los metadatos por sí solos no prueban autoría. La API de procedencia solo busca señales compatibles con los formatos/proveedores que admite. En esta primera versión, video y Office reciben análisis técnico parcial, no un clasificador estadístico de IA.

## Ejecutar
Requiere Node.js 22+ y ffmpeg/ffprobe.

```bash
npm install
cp .env.example .env
npm start
```

Abrir http://localhost:3000.

## Variables
- `PORT`: puerto HTTP (Railway asigna PORT).
- `OPENAI_API_KEY`: opcional; se mantiene exclusivamente en el servidor.
- `MAX_FILE_MB`: límite por archivo (máximo 50 MB).
- `RATE_LIMIT_PER_HOUR`: límite de análisis por IP/hora.

## Despliegue Railway
Conecta este repositorio desde Railway. Se utiliza Dockerfile e instala ffmpeg para leer metadatos de video. Configura las variables en Railway; nunca publiques claves en el frontend.

## Privacidad
Los archivos se procesan en memoria y no se guardan en una biblioteca pública. Los temporales usados para ffprobe se eliminan al terminar. Antes de una apertura masiva, añade política de privacidad, monitorización, cuotas y pruebas de seguridad.

## Próximas fases
1. Validación criptográfica C2PA con SDK oficial.
2. Integración autorizada de detectores estadísticos de imágenes.
3. Extracción y análisis por separado de imágenes/fotogramas en PPTX, DOCX y video.
4. Cola de trabajos, cuotas, borrado y reportes PDF.

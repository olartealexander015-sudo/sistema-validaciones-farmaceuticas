# Sistema de Gestión de Validaciones Farmacéuticas
ACA individual - Ingeniería Web, CUN. Autor: Jaime Alexander Olarte Perez.

## Requisitos y ejecución
Instalar Node.js 22.5 o superior. No requiere instalar paquetes ni conexión a Internet para uso local.

```bash
npm start
```
Abrir http://localhost:3000. Para ejecutar las pruebas: `npm test`.

## Arquitectura
Navegador (HTML/CSS/JavaScript responsivo) -> HTTP/JSON -> Node.js (`node:http`) -> SQLite (`node:sqlite`). Base de datos persistente `validaciones.db`, creada automáticamente. Entidades: `equipos` (id, codigo, nombre, area) y `validaciones` (id, equipo_id FK, tipo IQ/OQ/PQ, fecha, estado, observaciones). Relación 1:N.

## API
`GET /api/health`; `GET /api/equipos`; `GET /api/equipos/:id`; `POST /api/equipos`; `PUT /api/equipos/:id`; `DELETE /api/equipos/:id`; los mismos métodos para `/api/validaciones`. HTTP 200 lectura/cambio/eliminación, 201 creación, 400 validación, 404 inexistente, 409 integridad, 500 error interno.

Equipo JSON: `{"codigo":"EQ-001","nombre":"Autoclave","area":"Producción"}`. Validación JSON: `{"equipo_id":1,"tipo":"IQ","fecha":"2026-12-27","estado":"Pendiente","observaciones":"Registro inicial"}`.

## Seguridad y alcance
Validación de campos, consultas parametrizadas, integridad referencial y salida segura con nodos de texto. Prototipo académico: no tiene autenticación, permisos ni auditoría regulatoria; no usar con datos reales GxP. Antes de producción se requieren HTTPS, autenticación, gestión de secretos, trazabilidad, backups y validación CSV conforme al sistema de calidad.

## Nube
Propuesta: ejecutar en instancia Oracle Cloud Always Free compatible con Node.js 22, configurar firewall y reverse proxy HTTPS, variables PORT y persistencia de SQLite en volumen con respaldo. **No se ha desplegado**; confirmar cuotas, elegibilidad y costos vigentes directamente en consola antes de crear recursos. No exponer puerto 3000 públicamente sin proxy TLS.

## Pendientes para entrega
Publicar repositorio Git, realizar despliegue real en capa gratuita, capturar pantalla de interfaz y consola Cloud, grabar video visible de máximo cinco minutos y añadir enlaces verificables al PDF final. La solución usa JavaScript sin framework de componentes, una desviación frente al requisito de React/Angular/Vue; migrar el frontend a React si el docente exige cumplimiento estricto.

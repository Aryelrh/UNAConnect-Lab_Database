# UNAConnect-Lab_Database

Laboratorio de base de datos MongoDB para el proyecto UNAConnect. Incluye operaciones CRUD de colecciones, gestión de mensajes y consultas complejas.

## Contenido

### Colecciones Principales
- **mensajes**: Almacena mensajes entre usuarios con soporte para texto y publicaciones compartidas
- **usuarios**: Perfiles de usuarios
- **publicaciones**: Contenido compartido
- **comentarios**: Comentarios en publicaciones

### Operaciones Realizadas
- Creación y gestión de colecciones
- Inserción de documentos (CRUD)
- Consultas con filtros y ordenamiento
- Actualización de estados
- Consultas cruzadas entre colecciones

## Documentación

- **Información detallada**: Consulta el PDF incluido en el repositorio
- **Diagrama visual**: Ver [index.html](index.html) para el diagrama en formato HTML
- **Infraestructura**: Usa `docker-compose.yml` para ejecutar MongoDB localmente

## Estructura de Mensajes

```javascript
{
  conversation_id: "USR001-USR004",
  remitente_id: "USR-001",
  destinatario_id: "USR-004",
  tipo: "texto" | "publicacion",
  contenido: { cuerpo: "...", publicacion_id: "..." },
  fecha: new Date(),
  leído: true | false,
  fecha_lectura: new Date()
}
```

## Requisitos

Docker Compose está configurado para ejecutar MongoDB localmente. Ver `docker-compose.yml`
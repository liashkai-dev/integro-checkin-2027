
# ÍNTEGRO Check-in 2027

Sistema de preinscripción y organización para el campamento ÍNTEGRO.

## Proyecto

- **Nombre:** ÍNTEGRO Check-in
- **Año:** 2027
- **Fecha del campamento:** 22 de enero de 2027
- **Zona horaria:** Honduras (America/Tegucigalpa)
- **Frontend:** HTML, CSS y JavaScript
- **Base de datos:** Firebase Firestore
- **Autenticación:** Firebase Authentication
- **Publicación:** GitHub Pages
- **Plan previsto:** Firebase Spark y servicios gratuitos.

## Funciones principales

- Inscripción pública de participantes.
- Administración privada de participantes.
- Catálogo de iglesias.
- Números únicos de inscripción y llegada.
- Registro de llegada al campamento.
- Organización de participantes por edades.
- Creación y asignación de equipos y colores.
- Registro del método de pago.
- Filtros combinables.
- Listas imprimibles y exportables a PDF.
- Archivo, restauración y eliminación de registros.

## Privacidad y seguridad

Los datos personales de participantes deben ser visibles únicamente para la administradora autorizada.

La inscripción pública puede consultar el catálogo de iglesias activas, pero no puede consultar los registros de participantes.

La aplicación debe utilizar reglas de seguridad de Firestore que validen las operaciones permitidas.

## Estructura del proyecto

```text
integro-checkin-2027/
├── index.html
└── README.md
```

## Configuración de Firebase

El proyecto utiliza Firebase Authentication y Cloud Firestore.

La cuenta administradora se identifica mediante su UID configurado en la aplicación y en las reglas de seguridad.

No publicar contraseñas, claves privadas ni credenciales administrativas en este repositorio.

## Activación de equipos

La asignación de equipos debe permanecer bloqueada antes del 22 de enero de 2027.

La administradora debe activarla manualmente el día del campamento.

## Estado del proyecto

En construcción. La aplicación y las reglas de seguridad deben probarse antes de utilizarse con participantes reales.

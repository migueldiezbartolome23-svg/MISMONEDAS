# 🪙 Mis euros

App web para controlar una colección de monedas de euro y saber al momento si tienes una o no.

## Qué incluye

| Pestaña | Para qué sirve |
|---|---|
| 🔍 Buscar | Buscar por país, valor y año. Con los tres responde sí o no; con menos, lista las que tienes (hace falta al menos país o año). |
| 2 € países | Caras nacionales de 2 € por país y año, y conmemorativas por temática. |
| España | Monedas de España de 1 céntimo a 2 €, por año. |
| Por tipo | Diseños de 1 céntimo a 1 € de todos los países, sin año. |
| 📊 Progreso | Cuántas tienes, cuántas faltan y porcentaje: total, por apartado y por país. |

## Cómo se usa

1. Toca un año, o el botón **Falta**, para marcar la moneda. Toca otra vez para desmarcarla.
2. Toca el círculo de un diseño para subir tu foto.
3. Activa **Solo lo que falta** (en 2 € países) para ocultar las que ya tienes. Sigue activo en España hasta que lo desactives.
4. Si falta una conmemorativa, añádela al final del país con año y motivo. Las añadidas así no se pueden borrar desde la app.

## Cómo leer los años

- **Verde:** la tienes.
- **Borde discontinuo:** no hay dato de tirada. Puede que no se acuñara para circulación, así que compruébalo.

## Guardado compartido (Firebase)

Todos veis y modificáis la misma colección, sin usuarios, con un código.

1. Crea la base de datos Firestore en modo producción.
2. `config.js` ya lleva la configuración del proyecto.
3. Copia `firestore.rules` en Firestore → Reglas, cambiando `CAMBIA-ESTE-CODIGO` por un código largo.
4. Sube todos los archivos a Hosting y comparte el enlace y el código.

Quien tenga el código puede cambiar o borrar todo. No lo escribas en el HTML. Sin configurar, la app guarda solo en el navegador.

## Datos y límites

- Conmemorativas: 603, con datos del Banco Central Europeo.
- Años y tiradas: catálogo Eurodex y Wikipedia (CC BY-SA 4.0).
- La clasificación por temáticas es automática y puede tener errores.
- Los nombres de los diseños normales conviene revisarlos, sobre todo los más recientes.
- No distingue las cecas alemanas (A, D, F, G, J).
- No incluye fotos oficiales.

## Posibles mejoras

- Control de monedas repetidas para intercambio.
- Marcar las cecas alemanas por separado.
- Copia de seguridad en Excel.

## Actualizaciones

En cada actualización, pon el mismo número nuevo en `VERSION` (dentro de `index.html`) y en `version.json`. Las apps abiertas se bloquean en un minuto como máximo, hasta que se pulse Recargar.

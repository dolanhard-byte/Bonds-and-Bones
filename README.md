# Atlas de la deuda

Mapamundi interactivo de la deuda pública, la deuda sobre el PIB y los bonos del Estado, con minijuegos, rangos y logros.
Es una web estática: no necesita servidor ni base de datos.

## Publicarlo en Vercel

**Opción A, desde GitHub (recomendada, se actualiza sola)**
1. Crea un repositorio nuevo en GitHub y sube el contenido de esta carpeta.
2. En vercel.com pulsa «Add New… → Project», importa el repositorio y pulsa «Deploy». No hay que configurar nada: Framework Preset «Other», sin comando de build.

**Opción B, desde la terminal**
1. Instala Node.js si no lo tienes.
2. Abre una terminal en esta carpeta y ejecuta `npx vercel` (te pedirá iniciar sesión la primera vez).
3. Cuando funcione, publica la versión definitiva con `npx vercel --prod`.

## Instalarlo en el escritorio
Abre tu enlace de Vercel en Chrome o Edge y pulsa «Instalar en el escritorio» en el panel de arriba (o el icono de instalar de la barra de direcciones). En Safari para Mac: Archivo → Añadir al Dock.

## Diferencias con la versión dentro de Claude
- El progreso se guarda en el navegador de cada persona (no se sincroniza entre dispositivos).
- No hay clasificación en vivo; esa parte solo funciona dentro de Claude.

## Datos
Instantánea del 3 de diciembre de 2026: FMI (World Economic Outlook) y worldgovernmentbonds.com. Para actualizarlos hay que regenerar `index.html`.

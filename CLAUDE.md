# Proyecto Fundares · GreenImpact

Plataforma de trazabilidad de reciclaje. Los recolectores registran en campo lo que
recolectan (materiales + kg, foto y GPS), todo se guarda en Supabase como centro de
datos, y un portal le muestra al cliente su impacto ambiental y sus recolecciones.

## Arquitectura (cómo se conecta todo)

```
App recolector (PWA)  --POST-->  Edge Function "registrar-informe"  --insert-->  Supabase  <--lee--  Portal cliente
```

- La app NO escribe directo a la base: manda el informe a la Edge Function, que lo
  **valida** (recolector activo, geocerca, pesos), sube la foto al Storage e inserta.
- El **enlace** entre la app y el portal es el campo `recolector_id`: el recolector
  inicia sesión con su ID (ej. `R-001`), ese ID viaja en cada informe y apunta a la
  tabla `recolectores` (y de ahí a su recinto y afiliado).
- El portal lee `informes` + `informe_residuos` y agrupa por recolector y por material.

## Estructura

```
fundares/
├── app-recolector/      PWA del recolector (HTML/JS puro, offline-first)
│   ├── index.html        login + formulario (materiales, foto, GPS, cola offline)
│   ├── manifest.webmanifest, sw.js, icon-*.png
├── portal-cliente/
│   └── index.html        portal ESG del cliente (impacto + recolecciones + export Excel/PDF)
├── supabase/
│   ├── schema.sql        tablas: afiliados, recintos, recolectores, informes,
│   │                     informe_residuos, tipos_residuo + vistas de reporte + triggers
│   └── functions/registrar-informe/index.ts   Edge Function (recibe y valida informes)
└── docs/
    └── guia-equipo.md    reparto de tareas y prompts del equipo
```

## Stack

- App recolector: HTML/CSS/JS puro, PWA instalable, cola offline en localStorage.
- Portal cliente: HTML + JS, SheetJS (Excel) y jsPDF (PDF) por CDN. Tipografía
  Instrument Serif/Sans. Paleta: #5da44f (predominante), #006462, #745341.
- Backend/datos: Supabase (Postgres + Storage + Edge Functions en Deno/TypeScript).

## Estado actual

- App recolector: funcional con DATOS DEMO. El `pushOne()` está listo para apuntar a
  la Edge Function; faltan las claves reales.
- Portal cliente: funcional con DATOS DEMO (arreglo `INFORMES` y `RECOLECTORES` en el
  `<script>`). Login solo de cliente (`cliente` / `cliente123`). El código del lado
  empleado quedó dormido en el archivo.
- Supabase: el `schema.sql` está listo para correr. La Edge Function está lista para
  desplegar. Falta crear el proyecto y conectar las dos apps.

## Cómo correr cada parte

- PWA: servir con `python3 -m http.server` desde `app-recolector/` y abrir en
  `localhost` (la cámara y el GPS solo funcionan en localhost o https).
- Portal: abrir `portal-cliente/index.html` (o servirlo igual). Datos demo, no requiere
  backend para verse.
- Supabase: pegar `supabase/schema.sql` en el SQL Editor; desplegar la función con
  `supabase functions deploy registrar-informe`.

## Tareas pendientes (prioridad)

1. Crear el proyecto Supabase y correr `schema.sql`; crear el bucket `evidencias`.
2. Poner Project URL + anon key en el `pushOne()` de la app y en el portal.
3. En el portal, reemplazar los datos demo por una función `cargarDatos()` que lea de
   Supabase (informes con sus `informe_residuos`, y `recolectores`).
4. Auth real: Supabase Auth + tabla `profiles` (role, recinto) y políticas RLS para que
   el cliente solo vea su recinto.
5. Opcional: suscripción Realtime en el portal para que los informes aparezcan en vivo.

## Convenciones

- Idioma del proyecto y de la UI: español.
- Un informe tiene MUCHOS materiales (filas en `informe_residuos`), no uno solo.
- Los residuos "excepcionales" (fuera del catálogo) se guardan con `excepcional = true`.
- No usar `sudo` para instalar nada. No exponer la service role key en el frontend
  (solo vive en la Edge Function).

# ¡Feliz 2027! Familia Atencio

Página estática (HTML + JS) con Supabase como base de datos y Vercel como hosting. No necesita build.

## 1. Supabase (base de datos)
1. Crea un proyecto en https://supabase.com (plan gratis).
2. Ve a **SQL Editor** → pega todo `supabase/schema.sql` → **Run**.
3. Ve a **Project Settings → API** y copia la **Project URL** y la clave **anon/publishable**.
4. Pégalas en `config.js`. (La clave anon es pública por diseño; la seguridad la dan las políticas del SQL. Nunca uses `service_role`.)

## 2. Vercel (publicar)
- **Con GitHub:** sube esta carpeta a un repositorio → en https://vercel.com elige *Add New → Project* → importa el repo → *Framework Preset: Other*, sin comando de build ni carpeta de salida → **Deploy**.
- **Con CLI:** `npm i -g vercel`, luego `vercel --prod` dentro de la carpeta.

Comparte el enlace `*.vercel.app` con la familia.

## 3. Código del organizador
Está en la tabla `secrets` (por defecto `7887`). Para cambiarlo, en SQL Editor:
```sql
update secrets set v = 'NUEVO-CODIGO' where k = 'org_pin';
```
Un código de 4 dígitos se puede adivinar probando muchas veces; usa uno de 8 o más caracteres.

## Qué hace cada cosa
- **Todos** pueden leer, subir propuestas de comida y dejar sugerencias.
- **Solo con el código** se pueden: editar integrantes y pares, agregar/editar/quitar juegos, marcar sugerencias como avisadas y quitarlas.
- Datos iniciales (integrantes, comisiones, sorteo) están en `index.html` (`people0` y `PAIRS`) y se pueden cambiar luego desde Modo Organizador.

## Límites a tener en cuenta
- Los pares del sorteo son legibles por quien sepa inspeccionar la red del navegador. Es suficiente para el juego familiar, no para secretos.
- Los juegos se ocultan hasta el 20 de diciembre en la pantalla, pero no en la base de datos.

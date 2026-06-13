# Recicladora ARECO — Landing page

Sitio web de una sola página (estático) para Recicladora ARECO, listo para publicar en
**Vercel**. No necesita "build" ni programación: es HTML + imágenes.

## Qué incluye
- `index.html` — la página completa.
- `assets/` — las imágenes (ya comprimidas para que cargue rápido en celular).
- `favicon.png` — el iconito de la pestaña del navegador.
- `og-image.png` — la imagen que aparece al compartir el link por WhatsApp/Facebook.
- `vercel.json` — configuración de caché (no la tienes que tocar).
- `project/` — los diseños originales de Claude Design (NO se publican; puedes ignorarlos).

## Cómo publicarlo en Vercel (paso a paso, sin programar)

1. **Crear el repositorio en GitHub**
   - Entra a https://github.com/new
   - Ponle un nombre, por ejemplo `recicladora-areco`. Déjalo en **Public** o **Private**.
   - Crea el repositorio (no marques agregar README, ya tienes uno).
   - GitHub te mostrará unos comandos. Como el repo ya está iniciado en tu compu, solo
     necesitas conectarlo y subirlo (pídele a tu asistente que lo haga, o usa estos
     comandos en la Terminal dentro de esta carpeta):
     ```
     git remote add origin https://github.com/TU-USUARIO/recicladora-areco.git
     git push -u origin deploy-vercel
     ```

2. **Conectar con Vercel**
   - Entra a https://vercel.com y crea una cuenta (puedes entrar con tu cuenta de GitHub).
   - Clic en **Add New… → Project**.
   - Selecciona el repositorio `recicladora-areco`.
   - En **Framework Preset** elige **"Other"** (Otro).
   - **Build Command:** déjalo vacío. **Output Directory:** déjalo vacío (raíz).
   - Clic en **Deploy**.
   - En ~1 minuto te dará un link tipo `https://recicladora-areco.vercel.app`. ¡Listo!

3. **(Opcional) Tu propio dominio**
   - En el proyecto de Vercel → **Settings → Domains** puedes conectar un dominio propio
     (ej. `recicladoraareco.com`) si compras uno.

## Cómo cambiar el número o el mensaje de WhatsApp (si algún día hace falta)

Todo está en `index.html`. Busca (Ctrl+F / Cmd+F) `wa.me` y verás los enlaces:

```
https://wa.me/522412390763?text=Hola%2C%20vengo%20de%20su%20p%C3%A1gina%20web...
```

- **Número:** `522412390763` = 52 (México) + 2412390763. Para cambiarlo, reemplaza esos
  dígitos. ⚠️ Si los mensajes NO te llegan, prueba poniendo `5212412390763` (con un `1`
  extra después del 52, formato de móvil de México).
- **Mensaje:** es la parte después de `text=`, con los espacios escritos como `%20`.

Los teléfonos para llamar están como `tel:+523328926960` y `tel:+522412390763`.
El correo está como `mailto:ventas.arecorec@hotmail.com`.

## Probarlo en tu compu antes de publicar
Abre una Terminal en esta carpeta y corre:
```
python3 -m http.server 8000
```
Luego abre http://localhost:8000 en el navegador.

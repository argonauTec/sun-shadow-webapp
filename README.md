# SunShadow WebApp

WebApp estática para simular la posición solar y la dirección de las sombras.

## Uso local

Abre `index.html` para probar la simulación. Para que el GPS funcione, sírvela desde `localhost` o mediante HTTPS.

Ejemplo con Python:

```bash
python3 -m http.server 8000
```

Luego abre `http://localhost:8000`.

## Publicación

Puedes subir esta carpeta directamente a Vercel, Netlify, Cloudflare Pages o GitHub Pages.

## Funciones

- GPS real mediante `navigator.geolocation`
- Latitud/longitud manual
- Fecha mediante slider
- Hora mediante slider
- Azimut y altura solar
- Dirección de la sombra
- Longitud estimada de sombra para un objeto vertical de 1 m
- Diseño responsive para móvil y escritorio

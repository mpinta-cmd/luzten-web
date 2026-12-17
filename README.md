# LUZTEN · Sitio web

Tienda de camisas LUZTEN. Es un sitio estático (un solo `index.html`), publicado con GitHub Pages.

## Cómo actualizar los datos de contacto

Abre `index.html` y busca el bloque **CONFIGURACIÓN** al final del archivo:

```js
const LUZTEN = {
  whatsapp: "",   // con indicativo, sin + ni espacios. Ej: "573001234567"
  instagram: "luz__ten"   // sin @
};
```

Cuando pones el número, todos los botones de pedido abren WhatsApp con el mensaje de la camisa elegida.

## Cómo cambiar precios y camisas

Cada camisa es un bloque `<article class="rack-item">` en la sección `#coleccion`, con su foto de frente y de espalda en la carpeta `img/`. Cambia el nombre (`<h3>`), el precio (`<span class="price">`), la descripción (`<p>`) y el mensaje de pedido (`data-wa`).

## Dominio propio (www.luzten.com)

1. Compra el dominio en un registrador.
2. En GitHub: **Settings → Pages → Custom domain**, escribe `www.luzten.com` y guarda.
3. En el registrador, crea un registro **CNAME** de `www` apuntando a `mpinta-cmd.github.io`.
4. Cuando GitHub verifique el dominio, activa **Enforce HTTPS**.

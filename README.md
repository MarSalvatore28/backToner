# TonerExpress · Backend

API del e-commerce [TonerExpress](https://tonerexpress-ec.com), tienda en línea de suministros de impresión en Ecuador.

## Funciones

- **Cuentas:** registro con verificación por correo, inicio de sesión con JWT en cookie, roles y permisos por usuario.
- **Catálogo:** productos por marca y modelo, con imágenes, búsqueda por slug y activación o inactivación.
- **Carrito y envío:** carrito por usuario, direcciones de envío con una principal y precio de envío configurable.
- **Pagos:** checkout con tarjeta a través de Datafast, consulta del resultado y anulación.
- **Pedidos y facturación:** historial de pedidos con su detalle y datos de facturación por pedido.
- **Inventario:** control de stock por producto e IVA configurable desde el panel.
- **Documentación:** Swagger en `/docs`.

## Tecnologías

Node.js · Express · MySQL (`mysql2`) · JWT · bcrypt · Swagger · Datafast

## Cómo levantarlo

```bash
npm install
cp .env.example .env   # completa la base de datos, las claves y las credenciales de Datafast
node server.js
```

La API queda en `http://localhost:5000` y la documentación en `http://localhost:5000/docs`.

# Control administrativo – La Cremería

`Control_Restaurante_La_Cremeria.xlsx`: libro de Excel para llevar inventario, compras,
recetas / fichas técnicas, costeo y precios, ventas, mermas, planilla (CCSS/INS/provisiones),
gastos, cierre de caja, estado de resultados, punto de equilibrio, flujo de caja a 12 meses y dashboard.

- Celdas **azules** = se llenan; **grises** = se calculan solas. Empiece por la hoja `INICIO`.
- Los datos que trae son ejemplos ilustrativos: reemplácelos por los reales.
- Verifique las tasas CCSS, INS e impuesto de renta vigentes con su contador (hoja `CONFIG`).

Para regenerar el libro desde cero: `python3 administracion/generar_control_restaurante.py`

## QR para reseñas en Google (Ajá)

`qr-resena.html`: abre la página en el navegador para armar la tarjeta con el QR de reseñas en Google.
Ya trae todo lo de **Ajá**: su enlace de "Pedir reseñas" (https://g.page/r/CdWVjhm_RdyCECE/review),
su logo (incluido dentro de la página; el archivo limpio está en `imagenes/aja-logo.png`) y sus colores
(naranja `#F04B23`, crema `#F6F2E1`). Desde la página se puede elegir fondo de color o blanco, subir otro
logo, cambiar los textos y descargar la tarjeta de 4 × 6 pulgadas o solo el QR.

Imágenes listas para imprimir:
- `aja-qr-resena-tarjeta.png`: tarjeta de 4 × 6 pulgadas (10 × 15 cm) a 300 ppp.
- `aja-qr-resena-solo.png`: solo el QR, para el menú, la factura o la vitrina.

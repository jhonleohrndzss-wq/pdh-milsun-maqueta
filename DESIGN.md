# PDH Milsun — diseño

- Dirección: vitrina nocturna de perfumería. Frascos sobre marfil, fondo tinta, oro champán.
- Color: fondo `#0b0c0e`, superficie `#141519`, línea `#2a2b31`, texto `#f3eee4`, atenuado `#a29d93`, oro `#d8b56a`, vitrina `#efe9dd`.
- Tipografía: Cormorant Garamond 600 (titulares), Jost variable (texto). Autoalojadas, `woff2`.
- Forma: radios 4 px en tarjetas y botones; el hero usa arcos.
- Movimiento: solo `transform` y `opacity`; respeta `prefers-reduced-motion`.
- Rendimiento: LCP = frasco central del hero (`fetchpriority=high`); imágenes WebP de 640 px; sin librerías; peso inicial < 1 MB.
- Maqueta: `noindex`, sin SEO, sin cobros reales.

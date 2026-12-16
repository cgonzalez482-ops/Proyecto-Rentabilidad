# Rentabilidad · Hotel Chicamocha

Simuladores web para calcular la rentabilidad del Hotel Chicamocha:

| Carpeta | Sitio | Qué hace |
|---|---|---|
| [`habitaciones/`](habitaciones/index.html) | **Proyecto Rentabilidad** | Elige la habitación (12 del portafolio 2026) y el número de personas; muestra tarifa sin IVA, IVA, costo de desayuno, costo de la habitación, utilidad, margen, límites de personas y una gráfica. |
| [`salones/`](salones/index.html) | **Rentabilidad Salones** | 9 salones con sus montajes, jornada completa o media, horas extra, equipos, meseros y 133 productos de alimentos y bebidas; aplica el descuento del salón según el consumo (0 / 30 / 50 / 70 %). |

`index.html` en la raíz es una portada con enlaces a los dos sitios.

## Estructura

```
index.html                 Portada con los dos sitios
habitaciones/index.html    Proyecto Rentabilidad (todo en un solo archivo)
salones/index.html         Rentabilidad Salones (todo en un solo archivo)
firebase/reglas-firestore.txt   Reglas de seguridad de Firestore para los dos sitios
docs/GUIA.html             Guía paso a paso: Firebase, Netlify y uso del panel
netlify.toml               Configuración de Netlify (publica la raíz, sin compilar)
```

Cada sitio es un único archivo HTML: diseño, cálculos y conexión a Firebase. No hay que instalar nada ni compilar.

## Cómo funcionan los datos

- Los **valores originales** (tarifas, costos, servicios, menú) están dentro de cada `index.html`, en el objeto `DEF`.
- Lo que se edita desde el **panel de administración** se guarda en **Firebase Firestore** (proyecto `hotel-chicamocha`):
  - Habitaciones → documento `config/tarifas`
  - Salones → documento `config/salones2026b`
- Si Firebase no tiene nada guardado, o si los datos guardados son de una versión anterior, el sitio usa los valores de `DEF`.
- Solo los usuarios creados en **Firebase › Authentication** pueden iniciar sesión y guardar.

## Fuentes de los datos

- **Habitaciones:** Ficha técnica de habitación 2026 y Portafolio de Habitaciones 2026. Precios con IVA: Sencilla $261.800, Doble/Twin $301.070, Triple $384.370, Junior Suite $505.750, Suites Temáticas $561.680. Desayuno: costo $20.000 por persona (INC 8 %), venta al huésped $40.000.
- **Salones:** Costeo de salones de eventos 2023 (con aumentos 2026: material directo +7 %, mano de obra directa +24 %, CIF +7 %), Portafolio de Eventos 2026 y menú de alimentos y bebidas 2026.

## Publicar con Netlify desde este repositorio

1. En [app.netlify.com](https://app.netlify.com): **Add new site › Import an existing project › GitHub**.
2. Elige este repositorio. Deja *Build command* vacío y *Publish directory* en `.` (ya lo dice `netlify.toml`).
3. **Deploy**. Cada vez que se guarde un cambio en el repositorio, Netlify publica la nueva versión solo.
4. En **Firebase › Authentication › Configuración › Dominios autorizados**, agrega el dominio de Netlify.
5. En **Firebase › Firestore Database › Reglas**, pega el contenido de `firebase/reglas-firestore.txt` y publica.

Los enlaces quedan así: `https://TU-SITIO.netlify.app/habitaciones/` y `https://TU-SITIO.netlify.app/salones/`.

## Actualizar un sitio

Reemplaza el `index.html` de la carpeta correspondiente y guarda el cambio (commit) con una nota de qué cambió. Netlify lo publica en uno o dos minutos.

> Los datos de `firebaseConfig` no son secretos: solo dicen a qué proyecto conectarse. La seguridad la dan las reglas de Firestore y los usuarios de Authentication.

<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="AviControl. Una granja de pollos llevada desde el teléfono, dentro del galpón y sin señal: lo que pasó hoy, lo que cuesta y cuándo vender. Hecho con React, TypeScript, Dexie, PostgreSQL, Claude API y Tailwind. En la imagen, tres teléfonos con la app: el registro de hoy y el aviso de calor, una pollada con lo invertido en ella y su curva de crecimiento con el tema oscuro."></picture>

Engordar pollos deja poco margen: la mayor parte del gasto es alimento, y cada día de más puede comerse la ganancia. AviControl anota lo que pasa en el galpón y con eso responde a cuánto vender y qué día.

Está en producción. Lo que se ve aquí es la app real con una granja inventada, porque en la de verdad hay [datos que no son para enseñar](#mi-parte-y-el-código).

También se puede [probar la demo](https://granja-demo-rd.vercel.app): es esta misma granja, no pide cuenta y lo que se anota ahí no sale del navegador.

## Un recorrido por la app

### El día se anota hablando

Se dice lo que pasó con las palabras de siempre y cada número va a su casilla. La app pasa los galones a litros y los sacos a libras, y nada se guarda sin revisarlo.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-dictado-movil.svg"><img src="screenshots/escena-dictado.svg" width="100%" alt="Se dice «murieron 3 de calor, se dieron 10 quintales y medio, 230 galones de agua, hizo 34 grados y se tapó un bebedero», y en el teléfono el registro del día queda lleno: 3 muertos por calor, 10.5 quintales de alimento y lo demás."></picture>

### Unas pocas aves dicen cuánto pesan todas

Mientras se pesa, calcula el promedio y el margen de error, y avisa cuándo ya basta. Después pone el lote contra la curva Cobb 500, que es el peso que le toca a cada edad.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-peso-movil.svg"><img src="screenshots/escena-peso.svg" width="100%" alt="En el teléfono, un pesaje con treinta aves anotadas y su promedio de 5.02 libras. Al lado, el último muestreo con su margen de error y qué tan parejas están, y la gráfica del lote contra la curva Cobb 500."></picture>

### A cuánto vender, y qué día

El precio mínimo sale de lo gastado y de lo que falta por gastar. Como cada día extra el pollo come más por cada libra que gana, la app busca el día en que esperar deja de convenir.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-precio-movil.svg"><img src="screenshots/escena-precio.svg" width="100%" alt="El precio mínimo para no perder, RD$45.51 la libra, y cuánto se gana a cada precio. Al lado, el mejor día para vender, el 45, con la curva de la ganancia y lo que cuesta esperar."></picture>

### La factura entra con una foto

Lee el papel del almacén, reconoce qué alimento trae cada saco y lo carga a la pollada que lo está comiendo. No cuenta lo tachado, reparte el ITBIS y avisa si el saco subió de precio.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-factura-movil.svg"><img src="screenshots/escena-factura.svg" width="100%" alt="A la izquierda, la factura en papel de una agropecuaria con un renglón tachado. A la derecha, lo que la app leyó: cada saco con su precio y la pollada a la que va, y el total que cuadra."></picture>

### El calor se avisa un día antes

Con el pronóstico de la zona calcula cuánto hará dentro del galpón y dice qué preparar según la edad de los pollos.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-calor-movil.svg"><img src="screenshots/escena-calor.svg" width="100%" alt="Aviso de calor peligroso para mañana: 35 grados afuera y unos 37 dentro del galpón a las dos de la tarde, con lo que hay que preparar para cada pollada según su edad."></picture>

### Las cuentas claras entre socios

Cada gasto dice quién lo pagó. La app reparte según lo acordado, dice quién le entrega cuánto a quién y hace una imagen para enviarla por WhatsApp.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-socios-movil.svg"><img src="screenshots/escena-socios.svg" width="100%" alt="El resumen de la pollada en una imagen lista para enviar, y las cuentas de dos socios al 60 y al 40 por ciento: lo que puso cada uno, lo que le falta y la ganancia estimada."></picture>

### En el teléfono y en la computadora

En el galpón se anota con el teléfono. En la computadora se corrige en tablas, con el teclado. Es la misma granja en las dos, con tema claro u oscuro.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-pantallas-movil.svg"><img src="screenshots/escena-pantallas.svg" width="100%" alt="La tabla de los días de una pollada en la computadora, con el tema oscuro, y delante un teléfono con la misma pollada en el tema claro."></picture>

## El teléfono no espera al servidor

Cada aparato guarda la granja completa y trabaja sin conexión. Cuando hay señal, el servidor pasa los cambios de uno a otro y manda los avisos.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-viaje-movil.svg"><img src="screenshots/escena-viaje.svg" width="100%" alt="El teléfono y la computadora guardan cada uno la granja completa y se ponen al día a través de un servidor con PostgreSQL. El servidor manda los avisos. Claude y Open-Meteo contestan directo al teléfono."></picture>

## Decisiones técnicas

<details>
<summary><b>Un filtro de Kalman para saber cuánto van a pesar</b></summary>
<br>

Al principio la app estiraba el último pesaje con la curva del estándar, y una pollada se vendió bastante por debajo de lo calculado. Ahora un filtro de Kalman junta todos los pesajes, le cree a cada uno según cuántas aves se pesaron y aprende de cómo cerraron las polladas anteriores.

El coste es que con poca historia el rango sale ancho. La app lo enseña así, en vez de dar un número redondo.
</details>

<details>
<summary><b>Los datos viven en el teléfono</b></summary>
<br>

En un galpón casi nunca hay señal, así que todo se lee y se escribe en IndexedDB. Una capa por debajo de las escrituras anota qué fila cambió, en la misma transacción, y eso es lo único que viaja al servidor.

El coste son los choques: si dos aparatos cambian la misma fila, queda la última que llega.
</details>

<details>
<summary><b>La IA lee y la app calcula</b></summary>
<br>

Claude devuelve lo que vio en la factura o lo que entendió del dictado, en JSON con un esquema fijo. Las conversiones, el reparto del ITBIS y las sumas las hace código con pruebas, que también revisa el NCF, el dígito verificador del RNC y el código QR de la DGII.

El coste es escribir esas reglas a mano. A cambio, un error de lectura se ve antes de guardarse.
</details>

<details>
<summary><b>El servidor no sabe nada de pollos</b></summary>
<br>

La app arma los avisos con sus propias cuentas y los sube ya escritos, cada uno con su fecha. El servidor solo los manda a su hora, y apunta cada tarea antes de empezarla porque la plataforma puede llamarla dos veces. Así las reglas viven en un solo sitio.

El coste es que un aviso dice lo que se sabía en la última sincronización.
</details>

<details>
<summary><b>Un código en lugar de cuentas</b></summary>
<br>

Nadie quiere otra contraseña en un galpón. Un código de 24 letras y números, creado al azar, une los aparatos de la granja, y el servidor guarda solo su huella.

El coste es que nadie puede recuperarlo desde fuera: se lee en un aparato que ya esté conectado.
</details>

## Calidad y límites

- 811 pruebas con Vitest y 52 recorridos de pantalla con Playwright. GitHub Actions los corre en cada pull request.
- La sincronización se prueba contra PostgreSQL en memoria, no contra un simulacro.
- El texto cumple el contraste AA en claro y en oscuro, y una prueba lo vigila.
- Está hecha para pollos de engorde Cobb 500. Otra línea necesita su propia tabla.
- Dictar, leer facturas y revisar el ciclo con IA piden una clave de Claude. Sin ella, todo se anota a mano.

## Mi parte y el código

Soy su único desarrollador: las cuentas de la granja, la interfaz, la sincronización y el servidor. Esta página enlaza la demo y no la app en uso, para que los datos de la granja sigan siendo de la granja. La de verdad la puedo mostrar en una entrevista, con el código.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.

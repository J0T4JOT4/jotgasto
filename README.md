# JOTGASTO

Gestor personal de ingresos, gastos y suscripciones recurrentes. Abre `index.html` en un navegador moderno. No necesita instalar nada ni crear una cuenta.

## Qué incluye

- Registro de ingresos y gastos con categoría, fecha y valor.
- Balance acumulado y resumen del mes.
- Gráfico de ingresos y gastos de los últimos 3 o 6 meses.
- Gráfico de gastos por categoría.
- Suscripciones con cobros mensuales, semanales o anuales. Al abrir JOTGASTO, registra los cobros cuya fecha ya llegó.
- Captura local opcional desde un Atajo de Apple Wallet con el formato `#jotgasto:v1?amount=12000&merchant=Tienda`.
- Selección de moneda y descarga de una copia de los datos en JSON.
- Uso sin conexión después de abrir la página una vez con internet y esperar el indicador “Lista sin conexión”.

## Datos y Nequi

Los movimientos quedan en el almacenamiento local del navegador de este dispositivo. JOTGASTO no solicita ni guarda contraseñas, PIN, códigos ni credenciales de Nequi. Tampoco se conecta a Nequi ni ejecuta pagos. Las suscripciones son registros para llevar tus cuentas; no hacen cargos al servicio.

JOTGASTO guarda sus archivos de la app para abrirlos sin internet después de la primera visita online. En iPhone, puedes usar Compartir → Añadir a pantalla de inicio para abrirla como una app. Los movimientos permanecen en ese navegador/dispositivo y no se sincronizan entre dispositivos.

La conexión directa a una cuenta personal depende de que Nequi ofrezca una integración oficial para consultar movimientos y de que la app pase su autorización. Las APIs públicas de Nequi que se muestran para negocios son soluciones de pago para comercios, no una conexión general para leer movimientos personales. Como alternativa, se puede añadir importación de un extracto si Nequi permite descargarlo en un formato compatible.

El almacenamiento del navegador no está cifrado por esta app. Usa un perfil de navegador privado y protegido con contraseña si compartes el dispositivo. El archivo de exportación contiene información financiera: guárdalo en un lugar privado.

## Captura desde Apple Wallet (iPhone)

Si pagas con la Tarjeta Nequi Visa desde Apple Pay, Atajos puede usar una automatización de tipo **Transacción** al tocar esa tarjeta. El atajo puede abrir la dirección de JOTGASTO añadiendo el fragmento `#jotgasto:v1?amount=IMPORTE&merchant=COMERCIO` (codifica el nombre del comercio para URL). JOTGASTO lee el importe y comercio, registra el gasto como **Otros** y limpia el fragmento de la barra de direcciones. Los datos del fragmento viajan después de `#`, por lo que no forman parte de la petición HTTP al servidor; el registro queda en el almacenamiento local de Safari.

Esto solo captura pagos hechos con esa tarjeta mediante Apple Pay y si Atajos entrega los datos de la transacción en tu versión de iOS. No detecta pagos por QR, transferencias ni pagos hechos dentro de Nequi. Nunca pongas claves, PIN ni códigos en el atajo o el enlace.


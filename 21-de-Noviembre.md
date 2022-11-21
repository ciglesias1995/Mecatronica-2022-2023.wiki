En este tema estudiaremos la comunicación entre circuitos mediante envío de datos y la recepción de los mismos.
La comunicación se realiza mediante cables. Los chips síncronos transmiten los datos en cada tic de reloj (ciclo).
La señal de validación es una señal de control empleada para indicar que hay un dato disponible para que el receptor lo capture. Esto nos permite meter retrasos.
### Comunicaciones serie
Se basan en el envío secuencial de bits.
*Comunicaciones en serie síncronas. Usamos dos cables: uno para el envío de bits y otro para la señal de reloj. Ejemplos de ella son los buses SPI e I2C.
*Comunicaciones en serie asíncronas. No tienen cable para la señal de reloj, cada circuito tiene su propio reloj. La velocidad de transmisión ha de ser conocida a priori por ambas partes.
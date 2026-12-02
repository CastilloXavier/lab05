# Guardrails

### Porque importa el orden en el que se ejecutan los guardrails?

El orden es importante porque cada guardrail trabaja sobre lo que le deja el anterior.
En nuestro caso, limpiarEntrada debe ir primero porque filtrarTema ya envía el mensaje
al proveedor para clasificarlo: si fuera al revés, compartiríamos datos sensibles del
cliente. Después, filtrarTema evita gastar tokens en consultas que nuestro servicio no
atiende: si bloquea, no se hace la llamada principal ni se ejecuta revisarSalida, que
actúa al final porque necesita la respuesta del modelo.

### Qué guardrail añadirías si el asistente pudiera ejecutar acciones, como anular una factura.

Añadiría un guardrail de aprobación antes de ejecutar la acción. Si el cliente quiere
anular una factura, primero comprobaría con código que puede hacerlo (que la factura es
suya y está en un estado anulable). Después le pediría confirmación y una persona la
aprobaría antes de ejecutarla. No basta con revisar la respuesta, porque para entonces
la factura ya estaría anulada.
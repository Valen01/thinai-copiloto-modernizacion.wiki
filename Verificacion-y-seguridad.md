# Verificación y seguridad

## Informe de verificación y niveles de evidencia

El Verificador emite un solo informe con tres respuestas:

1. **Reglas cumplidas.** Para cada regla de negocio, si el código nuevo la cumple.
2. **Código sin regla.** Clases y funciones que no tienen regla de origen, con una nota de si son necesarios (apoyo técnico) o sospechosos.
3. **Equivalencia funcional.** Para cada escenario, si el resultado del código nuevo es igual al esperado según el legacy.

Además hace una prueba de sensibilidad: cambia a propósito comparaciones de borde (por ejemplo `>` por `>=`) y comprueba que las pruebas lo detecten.

**Niveles de evidencia.** Cada escenario declara de dónde sale su resultado esperado:

| Nivel | Significado |
|---|---|
| Ejecución | Se corrió el legacy y se comparó la salida |
| Lectura | El resultado esperado se dedujo leyendo el código legacy |

Si ningún escenario se ejecutó contra el legacy, el veredicto es **«EQUIVALENTE POR LECTURA (no demostrado por ejecución del legacy)»**. Es el único veredicto honesto cuando no existe un entorno donde correr el legacy.

**Diferencias esperadas.** Las que el Validador declaró (cambios por seguridad, integridad o regulación) no cuentan como diferencia inesperada.

## Seguridad y privacidad

**Clave de API.** Se lee de la variable de entorno `ANTHROPIC_API_KEY`. No se guarda en archivos ni en `log.txt`.

**Alcance del agente.** Las herramientas están confinadas a la carpeta de la corrida: las rutas se validan, algunos archivos tienen lectura denegada y `run_python` solo permite el módulo `pytest`. El agente no puede ejecutar comandos arbitrarios.

**Servidor local.** La pantalla escucha solo en `127.0.0.1`, así que no es accesible desde otras máquinas.

**Datos enviados al modelo.** El código legacy sale de su equipo hacia la API de Anthropic. Antes de usar un legacy real con datos de clientes, confirme que la política de su organización lo permite.

**En el código generado.**

- La compuerta busca patrones de secretos y exige enmascaramiento de datos personales.
- En la corrida de referencia, la regla R-041 cambió una traza de depuración que imprimiría el nombre del cliente para que lo enmascare.
- El `tenant_id` es obligatorio en puertos y API para aislar a cada cliente.

**Límite.** El escaneo de la compuerta se basa en patrones. No reemplaza un análisis de vulnerabilidades ni una revisión de seguridad independiente.

## Costos, límites y robustez

**Qué consume saldo.** Solo las llamadas al modelo de las etapas 1, 3, 4 y 5. Los controles automáticos no cuestan nada.

**Caché de instrucciones.** Se marca con `cache_control` el sistema y el último mensaje, de modo que las lecturas repetidas se facturan como caché. En la corrida de referencia hubo 73.189 tokens de salida y 5.377.379 leídos desde caché. Sin caché, una corrida anterior superó los 6,4 millones de tokens de entrada.

**Robustez de las llamadas.**

- Respuesta en streaming (SSE), con etiqueta de actividad en la pantalla.
- Reintentos ante errores 429 y 5xx, respetando `retry-after`, hasta 5 veces.
- Tiempo máximo de 120 s sin recibir datos.
- `max_tokens` de 32.000. Si una respuesta se corta, las herramientas pendientes reciben un resultado de error y el agente continúa.
- Soporte de `pause_turn`.

**Conversaciones largas.** Al superar 450.000 caracteres, la conversación se reinicia con un resumen. No se modifican mensajes anteriores: las firmas de los bloques de razonamiento están ligadas al contenido previo y alterarlas produce un error 400.

**Razonamiento.** El parámetro `thinking` usa el modo `between_tools`. Si la API no lo acepta, se vuelve a intentar sin él.

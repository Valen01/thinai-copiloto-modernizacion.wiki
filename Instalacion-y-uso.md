# Instalación y uso

## Instalación y puesta en marcha en Windows

**Requisitos**

- Windows con PowerShell y Python 3.11 o superior (la corrida de referencia usó Python 3.14).
- Paquetes `pytest` y `pyyaml`. La aplicación los comprueba al arrancar y avisa si faltan.
- Una clave de API creada en la Consola de Claude, con saldo.
- Conexión a internet para llamar a la API.

**Pasos**

1. Descomprima `pipeline_app.zip` y abra PowerShell dentro de la carpeta `pipeline_app`.
2. Instale las dependencias: `pip install pytest pyyaml`.
3. Defina la clave en esa ventana: `$env:ANTHROPIC_API_KEY = "su-clave"`.
4. Arranque: `python app.py`.
5. Abra `http://127.0.0.1:8765` en el navegador.

La clave solo vive en la ventana de PowerShell. No se escribe en archivos ni en el registro de la corrida.

**Comprobación rápida.** `python tests/prueba_de_flujo.py` corre el flujo completo contra un servidor falso de la API, sin gastar saldo. Termina con el mensaje de reanudación correcta.

## Uso de la pantalla

1. **Panel de corridas anteriores.** Aparece arriba. Lista las carpetas de `runs` y marca qué etapas ya pasaron. Elija una y pulse **Reanudar** para continuar sin repetir lo hecho.
2. **Entrada.** Cargue los archivos legacy de un caso nuevo y pulse el botón de ejecutar.
3. **Progreso.** Cada etapa muestra su estado. Una etiqueta de actividad indica qué hace el modelo en ese momento (por ejemplo, leyendo un archivo o escribiendo código), y el registro muestra los reintentos.
4. **Métricas.** Una ficha muestra los tokens de salida y los leídos desde caché.
5. **Resultados.** Al terminar se habilitan dos descargas: el ZIP del proyecto y el informe de verificación.

Si una etapa falla, la corrida queda guardada. Corrija la causa (por ejemplo, saldo o red) y reanude desde ese punto.

## La carpeta de cada corrida y la reanudación

Cada corrida vive en `runs/<fecha>-<hora>/`, por ejemplo `20261113-145231`. El orquestador escribe allí tres tipos de información:

- `estado.json`: qué etapas terminaron, con sus métricas. Se guarda al cerrar cada etapa (punto de control).
- `log.txt`: el registro, incluidos los reintentos y las pausas.
- Los productos de cada etapa: reglas, reglas limpias, proyecto generado e informe.

**Cómo reanuda.** Al elegir una corrida, el orquestador lee `estado.json` y retoma desde la primera etapa sin terminar (parámetro `desde`). Las etapas anteriores no se vuelven a pagar. En la corrida de referencia, la etapa 4 falló una vez y se retomó así, sin repetir las tres primeras.

**Corridas sin `estado.json`.** Si la carpeta es de una versión anterior, `reconstruir_estado` deduce las etapas ya pasadas a partir de los archivos que existen. Los archivos `._*` y `.DS_Store` (basura de macOS al comprimir) se ignoran.

**Nota de reanudación.** Al retomar, el agente recibe una nota (`NOTA_REANUDAR`) que le dice que parte del trabajo ya existe y debe revisarlo en lugar de rehacerlo.

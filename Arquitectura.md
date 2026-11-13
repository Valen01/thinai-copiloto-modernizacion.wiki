# Arquitectura

## Arquitectura del copiloto

El copiloto es una aplicación local en Python (biblioteca estándar, sin framework web) con cinco capas.

| Capa | Responsabilidad | Archivo |
|---|---|---|
| Pantalla | Página única con progreso por etapa, métricas, descargas y panel de reanudar | `ui/index.html` |
| Servidor | Servidor `http.server` en `127.0.0.1:8765`; expone los endpoints de la pantalla | `app.py` |
| Orquestador | Ejecuta las etapas en orden, guarda `estado.json` y `log.txt`, y reanuda corridas | `pipeline.py` |
| Agentes | Llamadas a la API de mensajes de Anthropic con uso de herramientas | `agent.py` |
| Controles | Scripts que verifican cada etapa sin usar el modelo | `trace_rules.py`, `autoaprobar.py`, `consolidar_reglas.py`, `gate_codigo.py`, `verificar.py` |

**Herramientas del agente.** Cada agente puede usar `list_files`, `read_file`, `write_file` y `run_python`. Las rutas están confinadas a la carpeta de la corrida, hay archivos con lectura denegada y `run_python` solo ejecuta el módulo `pytest`.

**Por qué esta separación.** El modelo propone; los controles deterministas deciden si lo propuesto cumple. Así, un error del modelo no pasa a la siguiente etapa sin que un script lo detecte.

## Los cuatro agentes

| Agente | Recibe | Entrega | Control que lo revisa |
|---|---|---|---|
| Extractor | Archivos legacy con líneas numeradas | Reglas de negocio en JSON, cada una con cita literal, más preguntas abiertas y glosario | `trace_rules.py`: cada cita debe existir en el código |
| Validador PO | Reglas aprobadas automáticamente y las que requieren revisión | Un solo `reglas_limpias.json` con decisión por regla | `consolidar_reglas.py` |
| Generador | Reglas limpias | Proyecto hexagonal con pruebas, OpenAPI y ADR | `gate_codigo.py` (compuerta de calidad) |
| Verificador | Código legacy y ZIP del generador | Informe de verificación | `verificar.py` |

**Extractor.** Trabaja en dos pasadas independientes, A y B. La segunda sirve de contraste: si ambas llegan a la misma regla, hay consenso.

**Validador PO.** Simula a un Product Owner bancario técnico. Solo las reglas de seguridad, integridad de datos o regulación pueden cambiar el comportamiento del legacy, y cada cambio se declara como `diferencia_esperada`.

**Generador.** Itera hasta que la compuerta aprueba: estructura, dominio puro y sin `float`, complejidad ≤ 10, secretos y enmascaramiento, `tenant_id` en puertos y OpenAPI, al menos tres ADR, marcadores `REGLA`, y pruebas con cobertura ≥ 80 %.

**Verificador.** Recibe dos entradas, los archivos legacy y el ZIP, y arma escenarios leyendo el legacy.

## Controles automáticos

Son scripts de Python que no usan el modelo. Dan el mismo resultado cada vez que se ejecutan sobre los mismos archivos.

| Script | Etapa | Qué comprueba |
|---|---|---|
| `trace_rules.py` | Extractor | Que cada cita de cada regla aparezca literalmente en el archivo y la línea indicados |
| `autoaprobar.py` | Aprobación automática | Los cinco criterios de la política v1.0 (sección siguiente) |
| `consolidar_reglas.py` | Validador PO | Que las decisiones queden en un único `reglas_limpias.json` coherente |
| `gate_codigo.py` | Generador | La compuerta de calidad del código (sección «El código generado», en [Arquitectura](Arquitectura)) |
| `verificar.py` | Verificador | Que el informe cruce reglas, escenarios y código sin regla |

Si un control rechaza el resultado, el orquestador devuelve los hallazgos al agente y le pide corregir. Esto se repite por un número limitado de rondas (`loop(s, task, check, rounds)`).

## Aprobación automática y gobierno del Validador

La política v1.0 aprueba una regla sin intervención solo si cumple los cinco criterios:

| Criterio | Exige |
|---|---|
| C1 | Citas presentes y verificadas |
| C2 | Confianza alta |
| C3 | Evidencia en al menos dos archivos |
| C4 | Consenso con la segunda pasada del Extractor |
| C5 | La regla no está marcada «no probado por ejecución» |

Resultado posible por regla:

- `aprobada_automatica`: cumple los cinco criterios.
- `requiere_revision_humana`: falla alguno de C1 a C5.
- `hallazgo_tecnico`: elemento técnico (no de negocio), que no pasa por aprobación de negocio.

**Alcance.** La aprobación automática reduce trabajo, pero no equivale a una validación del negocio.

**Gobierno del Validador.** El Validador PO decide si cada regla es aprobada, mejorada o rechazada. Solo las reglas de seguridad, integridad de datos o regulación pueden cambiar el comportamiento del legacy, y cada cambio queda declarado como `diferencia_esperada`, de modo que el Verificador no lo cuente como error. Sus decisiones son simuladas: un Product Owner real debe confirmarlas antes de producción.

## El código generado

El Generador produce un paquete Python con arquitectura hexagonal, diseño guiado por el dominio y multitenencia.

| Carpeta | Contenido |
|---|---|
| `domain/` | Entidades y reglas de negocio puras, sin acceso a base de datos ni a la red; dinero con `Decimal`, nunca `float` |
| `application/` | Casos de uso que orquestan el dominio a través de puertos |
| `adapters/inbound/` | Entradas: proceso por lotes y API HTTP |
| `adapters/outbound/` | Salidas: repositorios en memoria y auditoría |
| `shared/` | Utilidades comunes, como el enmascaramiento de datos |
| `bootstrap.py` | Ensamblado de las piezas |

Además incluye `openapi`, ADR numerados, pruebas con `pytest`, un `Makefile` y los scripts `run_demo.ps1` y `run_demo.sh`.

**Convenciones.** Cada función que implementa una regla lleva un marcador `REGLA` con su identificador. El `tenant_id` aparece en todos los puertos y en la API. Los datos sensibles se enmascaran antes de registrarse.

**Compuerta de calidad.** `gate_codigo.py` rechaza el proyecto si falla alguna de estas comprobaciones: estructura de carpetas, pureza del dominio, complejidad mayor que 10, secretos o falta de enmascaramiento, `tenant_id` ausente, menos de tres ADR, marcadores `REGLA` faltantes, o pruebas con cobertura inferior a 80 %.

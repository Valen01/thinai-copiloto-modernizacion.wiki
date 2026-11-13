# Solución de problemas y referencia

## Solución de problemas

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Falta `pytest` o `pyyaml` al arrancar | Dependencias sin instalar | `pip install pytest pyyaml` |
| Error 401 | Clave ausente o mal copiada | Revise `$env:ANTHROPIC_API_KEY` en esa misma ventana |
| Error 429 o 5xx | Límite de uso o servicio saturado | El copiloto reintenta solo (hasta 5 veces). Si persiste, espere y reanude |
| Error 400 «thinking block» o «invalid signature» | Historial de la conversación alterado | Use la versión actual: reinicia la conversación en vez de editarla |
| Error 400 en `tool_use` sin `tool_result` | Respuesta cortada por `max_tokens` | Corregido: ahora se devuelve un error de herramienta y el agente continúa |
| La pantalla parece detenida | El modelo trabaja sin salida de texto | Mire la etiqueta de actividad y `log.txt`; hay límite de 120 s sin datos |
| Una etapa falló | Red, saldo o error del modelo | Abra la corrida en el panel superior y pulse Reanudar |
| No aparece la corrida en el panel | Carpeta sin `estado.json` | Se reconstruye desde los archivos; verifique que esté dentro de `runs` |
| Cuesta más de lo esperado | Caché desactivada o conversación muy larga | Revise la ficha de tokens y la cifra de lecturas de caché |

## Referencia técnica

**Endpoints** (servidor en `127.0.0.1:8765`)

| Método y ruta | Función |
|---|---|
| `GET /api/state` | Estado de la corrida en curso |
| `POST /api/run` | Inicia una corrida nueva |
| `GET /api/runs` | Lista las corridas de la carpeta `runs` |
| `POST /api/resume` | Reanuda una corrida elegida |
| `GET /api/report` | Informe de verificación |
| `GET /api/download/zip` | Descarga el proyecto generado |
| `GET /api/download/report` | Descarga el informe |

**Archivos principales**

| Archivo | Rol |
|---|---|
| `app.py` | Servidor y endpoints; comprueba `pytest` y `pyyaml` al arrancar |
| `pipeline.py` | Orquestador, puntos de control, reanudación |
| `agent.py` | Llamadas a la API, herramientas, streaming, reintentos, caché |
| `ui/index.html` | Pantalla |
| `tests/prueba_de_flujo.py` | Prueba del flujo contra un servidor falso |

**Glosario**

- **ADR:** registro de una decisión de arquitectura.
- **Compuerta:** conjunto de comprobaciones que el código generado debe pasar.
- **Golden master:** salida real del legacy usada como referencia de comparación.
- **Hexagonal:** arquitectura que separa el dominio de sus entradas y salidas mediante puertos.
- **PO:** Product Owner, quien decide qué reglas de negocio valen.
- **Tenant:** cliente o inquilino aislado dentro de un mismo sistema.

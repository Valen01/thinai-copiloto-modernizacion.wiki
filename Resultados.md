# Resultados y limitaciones

## Resultados de la corrida de referencia 20261113-145231

El caso fue SIGSE, un módulo Oracle PL/SQL de liquidación de siniestros: 6 archivos y 1.098 líneas.

| Etapa | Resultado |
|---|---|
| Extractor | 45 reglas (32 de negocio y 13 técnicas) con 208 citas verificadas |
| Aprobación automática | 16 `aprobada_automatica`, 16 `requiere_revision_humana`, 13 `hallazgo_tecnico`. De las 16 en revisión, 15 no tienen evidencia en al menos dos archivos |
| Validador PO | 43 aprobadas, 2 mejoradas, 0 rechazadas, 0 diferencias esperadas |
| Generador | Paquete `claims_settlement`, 10 ADR, compuerta aprobada, complejidad máxima 9, cobertura 85,8 %, 133 pruebas |
| Verificador | 34 de 34 reglas cumplidas; 85 de 85 escenarios iguales; 0 diferencias inesperadas; 9 de 9 cambios de borde detectados |

**Mejoras del Validador.** R-036: un `CASE` sin `ELSE` pasa a dar error explícito. R-041: la traza de depuración enmascara el nombre del cliente.

**Veredicto.** Equivalente por lectura, no demostrado por ejecución del legacy.

**Hallazgos del Verificador.**

- `SettleOneClaim` hace COMMIT; el legacy lo deja al llamador (R-027).
- Un parámetro NULL ahora da `ParameterNullError` (ADR-006); el legacy seguía en silencio.
- 40 elementos sin regla, todos técnicos.
- Sin probar: lotes masivos, fechas con hora, más de 2 decimales y desborde de observaciones.
- Las reglas técnicas de código muerto (R-037 a R-040, R-042, R-043 y R-045) no tienen escenarios.

**Uso y tiempos.** 192 s en la etapa de generación y 369 s en la de verificación. La etapa 4 falló una vez y se reanudó.

**Nota sobre el conteo de pruebas.** El informe del Verificador menciona 81 casos, pero al ejecutar la suite se contaron 133 pruebas. Es una discrepancia pendiente de revisar en el Verificador.

## Limitaciones conocidas

- **Equivalencia por lectura.** El legacy no se ejecutó; no hay comparación contra salidas reales (golden master). Para demostrarla por ejecución se necesita un entorno donde correr el legacy con datos de prueba.
- **Aprobación automática.** Es una decisión de la IA aplicando criterios fijos, no una validación del negocio.
- **Product Owner simulado.** Sus decisiones deben ser confirmadas por un PO real.
- **Decisiones pendientes con el negocio.** El COMMIT dentro de `SettleOneClaim` y el error ante parámetros NULL.
- **Seguridad por patrones.** La compuerta no reemplaza un análisis de vulnerabilidades.
- **Escenarios no cubiertos.** Lotes masivos, fechas con hora, más de dos decimales y desborde de observaciones.
- **Reglas técnicas de código muerto.** Sin escenarios de prueba.
- **Un solo caso real.** Los resultados provienen de un sistema PL/SQL; con COBOL o RPG las cifras pueden ser distintas.
- **Persistencia.** El código generado usa repositorios en memoria; conectar una base de datos real es un trabajo posterior.
- **Pendiente.** Informe ejecutivo y análisis de vulnerabilidades completo.

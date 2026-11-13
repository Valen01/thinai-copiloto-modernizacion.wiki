# ThinAi — Copiloto de Modernización

Cuatro agentes de IA leen código legacy (COBOL, PL/SQL, RPG), lo convierten en un servicio moderno y comprueban que hace lo mismo. Proyecto del Hackathon AI 2026, reto 05.

## Cómo funciona

Extractor (dos pasadas independientes) → aprobación automática → Validador PO → Generador → Verificador. Entre cada agente hay un control automático que no usa el modelo.

**Salidas:** el proyecto moderno (ZIP) y un informe de verificación.

## Resultados de la corrida de referencia

Sistema de siniestros en PL/SQL (6 archivos, 1.098 líneas): 45 reglas con 208 citas verificadas, 133 pruebas, 85,8 % de cobertura, 85 de 85 escenarios iguales y 9 de 9 cambios de borde detectados.

**Veredicto honesto:** equivalente por lectura del código; el legacy no se ejecutó. Más detalle en [Resultados](Resultados).

## Páginas

- [Instalación y uso](Instalacion-y-uso)
- [Arquitectura](Arquitectura)
- [Verificación y seguridad](Verificacion-y-seguridad)
- [Resultados y limitaciones](Resultados)
- [Solución de problemas y referencia](Solucion-de-problemas)

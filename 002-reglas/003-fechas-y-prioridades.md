---
tipo: regla
id: 003
nombre: fechas-y-prioridades
version: 1.0
---

# Fechas y prioridades

- Obtener la hora real del sistema al registrar eventos. En PowerShell:
  `(Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')` para IDs de bitácora;
  `(Get-Date).ToUniversalTime().ToString('o')` para historial con offset UTC.
- En Bash pueden usarse `date -u +%Y%m%d-%H%M%S` para IDs y
  `date -u +%Y-%m-%dT%H:%M:%SZ` para historial. Si no hay reloj accesible, solicitar
  la fecha antes de crear un ID o registrar una hora; no inventarla.
- Fechas operativas: `YYYY-MM-DD`, y hora con offset si aplica. Interpretarlas en la
  zona horaria IANA configurada en el contexto. Aclarar fechas relativas ambiguas.
  Si no hay zona configurada, preguntar antes de interpretar «hoy», vencimientos locales
  o compromisos con hora. Esto no impide registrar hechos con timestamp UTC ni una
  fecha calendario explícita sin hora. No adoptar la zona del agente por defecto.
- Distinguir plazo comprometido, fecha objetivo propuesta y próximo seguimiento.
  No convertir una estimación en compromiso ni cambiar un compromiso sin indicación humana.
- Prioridad de solicitudes: `sin-definir`, `baja`, `media`, `alta`, `critica`.
  Registrar motivo y quién la estableció. El agente propone; el humano acuerda cambios.
- Ordenar considerando impacto, vencimientos, dependencias, tiempos de compra o externos
  y capacidad disponible. Explicar el motivo y los conflictos. No inventar duraciones.
- Una revisión de prioridades recomienda un orden; no modifica fechas o compromisos
  automáticamente. Los seguimientos anotados requieren consulta del espacio o integración.

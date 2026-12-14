# Caso 01 · Reducción del abandono en el registro de socios

> Caso anonimizado. Sin nombres de empresas ni pantallas con datos reales.

| Mi rol | Industria | Equipo |
|--------|-----------|--------|
| Product Owner | Club vacacional | 1 desarrollador interno · 1 externo |

## Product Goal
Lograr que el registro de nuevos socios en la app fuera lo suficientemente fluido como para reducir la dependencia del Call Center. La meta estaba conectada directamente con la adopción general de la app (más de 7,000 socios activos).

## Discovery
- Analicé el flujo completo del usuario de principio a fin (*end-to-end*).
- Identifiqué, con datos reales, el punto exacto de abandono.
- Cuantifiqué el impacto en la carga operativa del Call Center.

## Priorización
Frente a varias alternativas, prioricé la de **menor esfuerzo con mayor impacto inmediato**: dar al asesor la capacidad de **pre-registrar al socio durante la misma llamada**.

## Proceso: antes y después
> Diagrama simplificado con fines ilustrativos.
```mermaid
flowchart LR
  subgraph ANTES
    A1[El socio llama al Call Center] --> A2[El asesor lo orienta] --> A3[El socio completa el registro solo en la app] --> A4[Abandona y vuelve a llamar]
  end
  subgraph DESPUES
    B1[El socio llama al Call Center] --> B2[El asesor lo pre-registra durante la llamada] --> B3[El socio recibe su acceso ya configurado] --> B4[Entra a la app]
  end
```

## Historias de usuario clave
- *Como asesor, quiero registrar previamente al socio durante la llamada, para que no tenga que completar el proceso solo.*
- *Como socio, quiero recibir mi acceso ya configurado, para no repetir información que ya di por teléfono.*

## Resultado (outcome)
- Menos fricción en el registro.
- Registro asistido por el asesor.
- Mayor control sobre el proceso.
- **Más de 2,000 registros en el lanzamiento.**

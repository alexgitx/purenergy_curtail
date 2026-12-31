# Informe de licitaciones — 2026-12-31

**Estado de la ejecución: INCOMPLETA — sin licitaciones verificadas.**

## Resumen

No se ha incluido ninguna licitación vigente en este informe. Motivos:

1. **WebFetch bloqueado.** Los hosts `contrataciondelestado.es`, `ted.europa.eu`, `contratos.gobierto.es`, `licitapyme.com` y `www.euskadi.eus` no resuelven desde esta sesión (dominios fuera de la lista de red permitida). No se pudo abrir ninguna ficha de licitación, ni extraer `idEvl` de PCSP, ni confirmar plazos, presupuestos, CPV o expedientes.
2. **WebSearch sin resultados utilizables.** Las búsquedas (IA, ciberseguridad/SOC, analítica de datos/BI, TED, software a medida) devolvieron solo anuncios con plazo ya vencido (p. ej. CNMV plataforma de datos, 07/09/2026; Seguridad Social ciberseguridad, 11/12/2026; Ceuta/Melilla SOC, 24/11/2026; Sanidad analítica, 21/01/2026; Enresa IA, 27/07/2026), o avisos sin plazo ni URL original verificable.
3. **Plataformas no consultadas** (ESA, NSPA, EDA y portales regionales): no se alcanzaron por la misma restricción de red.

Por las reglas del encargo (URL directa a la plataforma original; sin datos inventados), **no se han registrado oportunidades en SmartBid** (`create_opportunity` no se ha invocado).

## Pistas sin verificar (no registradas)

| Referencia | Observación | Motivo de exclusión |
|---|---|---|
| AEE — SOC/NOC 24x7 ciberseguridad | Aparece en resultados de búsqueda; plazo no visible | Plazo y URL no verificados |
| CNMV — servicios SOC | Plazo no visible | Plazo y URL no verificados |
| Banco de España — consultoría IA (agregador) | Sin fecha ni URL original | Sin verificar |
| Diputació de Barcelona — contrato IA (agregador, plazo 13/10/2027 según agregador) | Dato de tercero | Sin verificar en origen |

## Tabla resumen

| Métrica | Valor |
|---|---|
| Total licitaciones | 0 |
| Presupuesto total | — |
| GO / REVIEW / WATCH | 0 / 0 / 0 |
| Próximo plazo | — |
| Por plataforma | PCSP 0, TED 0, ESA 0, regionales 0, agregadores 0 |

## Acción recomendada

Permitir en la configuración de red del entorno los dominios: `contrataciondelestado.es`, `ted.europa.eu`, `esatender.sso.esa.int`, `nspa.nato.int`, `eda.europa.eu`, portales regionales y agregadores, y relanzar la rutina.

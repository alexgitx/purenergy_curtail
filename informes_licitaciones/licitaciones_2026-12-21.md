# Informe de licitaciones — 2026-12-21

**Estado de la ejecución: INCOMPLETA — sin licitaciones verificadas.**

## Resumen

La ejecución automática de hoy no pudo verificar ninguna licitación vigente. No se ha registrado ninguna oportunidad en SmartBid, porque no se pudieron comprobar el plazo ni el enlace original de ninguna.

## Qué falló

- Las consultas con WebSearch devolvieron solo fragmentos de PDF de TED y del BOE, sin plazos vigentes confirmados. El motor de búsqueda dijo explícitamente que no pudo confirmar ninguna licitación con plazo en diciembre de 2026 o enero de 2027.
- WebFetch no pudo resolver ninguno de los dominios probados: `ted.europa.eu`, `contrataciondelestado.es`, `www.boe.es` y `contratos.gobierto.es`. El entorno cloud los bloquea (error `ENOTFOUND`).
- Sin acceso a esas plataformas no se pueden obtener los `idEvl` de PCSP ni los enlaces directos que exige el protocolo. No se han usado enlaces del BOE ni de agregadores como sustituto.
- No se llegaron a probar las plataformas regionales, ESA, NSPA, EDA ni otros agregadores, porque el bloqueo de red afecta al entorno.

## Pistas sin verificar (no registradas)

Estos datos proceden solo de resúmenes de búsqueda. No se han confirmado ni objeto, ni organismo, ni enlace original.

- Anuncio BOE-B-2026-41459 (18/12/2026): plazo de ofertas hasta el 18/01/2027 a las 23:59. Objeto desconocido.
- Anuncio BOE-B-2026-40506 (11/12/2026): plazo de ofertas hasta el 11/01/2027 a las 12:00. Objeto desconocido.
- CNMV, exp. 23/26 (plataforma de datos y analítica avanzada, unos 6,38 M€ estimados): plazo desconocido, probablemente vencido ya que el anuncio es de julio de 2026.

## Acción requerida

Para que la rutina funcione, hay que permitir estos dominios en la configuración de red del entorno: `contrataciondelestado.es`, `ted.europa.eu`, `www.boe.es`, `esatender.sso.esa.int`, `nspa.nato.int`, `eda.europa.eu`, las plataformas regionales y los agregadores. Las instrucciones están en la documentación de red de entornos de Claude Code en la web.

## Tabla resumen

| Concepto | Valor |
|---|---|
| Licitaciones verificadas | 0 |
| Presupuesto total | — |
| GO / REVIEW / WATCH | 0 / 0 / 0 |
| Próximo plazo | No verificado |
| Por plataforma | PCSP 0, TED 0, ESA 0, regionales 0, agregadores 0 |

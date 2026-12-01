# Family Office de agentes

Subagentes de Claude Code que simulan el equipo de asesores de un **Family Office
unifamiliar**: la oficina que administra el patrimonio de una familia empresaria
multigeneracional (empresa familiar, portafolio líquido, inversiones directas,
inmobiliario, estructuras en varias jurisdicciones y filantropía). Viven en
`.claude/agents/fo-*.md`.

Es un Family Office **ficticio**: ningún asesor representa a una persona o firma real,
y sus recomendaciones no son asesoría legal, fiscal, contable ni de inversión.

## Estructura

```
                    Consejo de Familia  (decide)
                            │
                 fo-consejero-independiente  (contrapeso)
                            │
                       fo-director  (coordina y consolida)
   ┌──────────────┬─────────┴──────┬───────────────┬──────────────────┐
 Patrimonio      Fiscal y legal   Familia          Protección         Legado
 fo-cio          fo-fiscal        fo-gobierno-     fo-riesgos-        fo-filantropia
 fo-inversiones- fo-legal-          familiar         proteccion
   directas        estructuras
 fo-contralor
```

| Agente | Rol | Cuándo usarlo |
|---|---|---|
| `fo-director` | Director (CEO) del Family Office | Encuadrar, coordinar y consolidar la recomendación al Consejo de Familia |
| `fo-consejero-independiente` | Consejero independiente externo | Contrapeso, conflictos de interés, voz de minoritarios y siguiente generación |
| `fo-cio` | Chief Investment Officer | Política de inversión (IPS), asignación de activos, gestores, concentración |
| `fo-contralor` | CFO / Contralor | Reporte consolidado, liquidez, presupuesto, banco familiar, controles |
| `fo-fiscal` | Asesor fiscal internacional | Residencia fiscal, herencias y donaciones, CRS/FATCA, sustancia |
| `fo-legal-estructuras` | Abogado patrimonial | Holdings, fideicomisos, fundaciones, testamentos, regímenes matrimoniales |
| `fo-gobierno-familiar` | Gobierno familiar y sucesión | Protocolo, Consejo de Familia, next-gen, conflictos entre ramas |
| `fo-inversiones-directas` | Inversiones directas e inmobiliarias | PE/VC, coinversiones, inmuebles, venta de la empresa familiar |
| `fo-riesgos-proteccion` | Riesgos y protección patrimonial | Seguros, seguridad física y digital, fraude, persona clave, stress tests |
| `fo-filantropia` | Filantropía e impacto | Fundación familiar, estrategia de donaciones, inversión de impacto |

Todos responden en español con el mismo formato (lectura, **recomendación**, fundamento,
impacto por generación y rama, riesgos, condiciones, preguntas para la familia,
validación externa, confianza).

**Acceso a datos.** `fo-cio` tiene acceso de solo lectura a Zacks y a las consultas de
cuenta del bróker (resumen, posiciones, saldos, asignación, desempeño, precios);
`fo-contralor` a resumen, saldos, posiciones y operaciones para conciliar. Ningún asesor
puede crear órdenes, alertas ni listas, ni ejecutar acciones externas. La información de
la familia no se envía en búsquedas web.

## Uso

**Consultar a un asesor:**

```
Pregúntale al fo-fiscal qué hay que revisar si un hijo se muda a España con acciones de la holding
Que el fo-cio revise mi portafolio en el bróker contra una política 60/40 global
Que el fo-gobierno-familiar proponga reglas de ingreso de la tercera generación a la empresa
```

**Comité del Family Office:**

```
/family-office ¿Vendemos el 40% de la empresa familiar a un fondo de private equity?
/family-office Plan de sucesión: el fundador tiene 72 años, 3 hijos (2 en la empresa) y 7 nietos
/family-office ¿Conviene crear una holding y un fideicomiso para las acciones de la empresa?
/family-office Todos los asesores: revisión anual del patrimonio familiar 2027
```

El comando encuadra la pregunta, convoca a los asesores pertinentes en paralelo
(el consejero independiente siempre), permite un contrapunto si hay desacuerdo y
`fo-director` emite un memorando al Consejo de Familia con recomendación, posiciones,
riesgos, preguntas pendientes y plan de acción.

## Relación con los otros equipos

- **Staff ejecutivo** (`/comite-ejecutivo`): opera la empresa (fintech).
- **Junta directiva** (`/junta-directiva`): supervisa la empresa y vota.
- **Family Office** (`/family-office`): cuida el patrimonio y la familia que es dueña.

Puedes encadenarlos: por ejemplo, la junta aprueba una oferta de compra por la empresa
y luego el Family Office analiza qué hace la familia con la liquidez.

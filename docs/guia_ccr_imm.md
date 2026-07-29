# Guía de referencia: CCR / IMM, CVA, regulación, estadística aplicada y big data
### Preparación técnica para el puesto "CCR IMM – Senior Consultant, Risk EPO Core (Santander BMC)"

---

## 0. Lectura crítica de la oferta antes de estudiar nada

Antes de sumergirte, entiende **qué puesto es y qué no es**, porque determina dónde inviertes las horas.

**Lo que la oferta pide como esencial:**
- Python (pandas, numpy, scipy)
- SQL sobre plataformas big-data (Hive/Spark)
- Estadística aplicada (distribuciones, tests de tendencia, métodos de outliers)
- **"Working knowledge"** de métricas CCR (SA-CCR, IMM, CVA) y regulación (CRR, BCBS 239)

**Lo que NO pide:** desarrollar modelos, calibrar procesos estocásticos, derivar precios, validación cuantitativa de modelos. La expresión *"working knowledge"* es deliberada: quieren alguien que **entienda el output del motor IMM, sepa de dónde viene cada número, detecte cuándo está mal y lo explique**. No quieren un quant de front office.

Las tres *key accountabilities* lo confirman:
1. **Portfolio analytics** → descomponer exposición y explicar movimientos.
2. **Data integrity** → detección de anomalías, reconciliación entre sistemas, calidad de datos, trazabilidad de linaje.
3. **Risk reporting** → MI, dashboards, analítica de stress y backtesting.

Esto es un **puesto de analítica de datos dentro de una función de riesgo de contrapartida**, no un puesto de modelización. Es exactamente el punto donde tu perfil (Python + BI + datos + mercados) encaja, siempre que cierres la brecha de dominio.

**Riesgo de enfoque más probable:** dedicar semanas a Monte Carlo, Hull-White y cálculo estocástico —que te van a preguntar de pasada— y llegar sin saber responder a *"¿cómo reconciliarías la EAD del motor IMM contra el sistema de capital y qué breaks esperarías encontrar?"*, que es la pregunta que realmente decide la contratación. Prioriza el eje **datos + regulación + interpretación** por encima del eje **matemáticas**.

**Nota sobre "Risk EPO – Core":** no des por hecho el significado del acrónimo (es nomenclatura interna). Pregúntalo en la primera llamada; llegar afirmando lo que no sabes es un coste barato de evitar.

---

# BLOQUE A — Counterparty Credit Risk (CCR)

## A.1 ¿Qué problema resuelve el CCR?

En un préstamo, la exposición es conocida: prestas 100, debes 100. En un derivado OTC, la exposición es **estocástica y bilateral**:

- Su valor puede ser positivo o negativo según evolucione el mercado.
- Hoy puedes deberle tú a la contrapartida; en seis meses puede ser al revés.
- Solo pierdes si la contrapartida incumple **cuando el valor neto es positivo para ti**.

CCR es, por tanto, el riesgo de que la contrapartida de un derivado o de una operación de financiación de valores (SFT: repos, préstamo de valores) incumpla antes del vencimiento cuando el valor de mercado te es favorable.

Tres características que lo hacen difícil:

1. **Exposición futura desconocida** → hay que simularla, no observarla.
2. **Es un híbrido mercado/crédito** → depende de factores de mercado *y* de la probabilidad de default.
3. **Se mitiga con contratos** → netting (ISDA Master Agreement), colateral (CSA), compensación central (CCP).

## A.2 Anatomía de la exposición

### Nivel 1: la operación individual
`V_i(t)` = valor de mercado (MtM) del trade *i* en el instante *t*.

### Nivel 2: el netting set
Un **netting set** es el conjunto de operaciones con una contrapartida bajo un acuerdo de compensación legalmente exigible (típicamente un ISDA Master con opinión legal favorable). Solo dentro del netting set puedes compensar valores positivos y negativos.

```
V_NS(t) = Σ_i V_i(t)
```

### Nivel 3: colateral
Si hay un CSA (Credit Support Annex), se intercambia colateral. Los parámetros que debes conocer de memoria:

| Parámetro | Qué es | Efecto en la exposición |
|---|---|---|
| **Threshold (TH)** | Exposición no colateralizada tolerada antes de pedir margen | TH alto → más exposición residual |
| **MTA** (Minimum Transfer Amount) | Importe mínimo de una llamada de margen | Añade "ruido" de exposición no cubierta |
| **IA / IM** (Independent Amount / Initial Margin) | Colateral adicional independiente del MtM | Reduce exposición; bajo UMR es obligatorio y segregado |
| **VM** (Variation Margin) | Colateral que sigue al MtM | Reduce exposición al nivel del threshold |
| **Rounding** | Redondeo de las llamadas | Ruido menor |
| **Frecuencia de remargin** | Diaria, semanal... | Menor frecuencia → mayor MPOR efectivo |
| **Haircuts** | Descuento sobre el valor del colateral | Colateral menos líquido → cubre menos |
| **NICA** | Net Independent Collateral Amount | Entra en la fórmula del RC de SA-CCR |

### Nivel 4: la exposición
```
E(t) = max( V_NS(t) − C(t) , 0 )
```
El `max(·, 0)` es lo que hace toda la matemática interesante: la exposición tiene una **opcionalidad implícita**. Su distribución no es normal ni siquiera aproximadamente: es no negativa, con **masa de probabilidad concentrada en cero** y **cola derecha larga**. Recuérdalo: es la causa de que casi ningún test paramétrico estándar sea directamente aplicable sobre datos de exposición.

### MPOR (Margin Period of Risk)
El tiempo que transcurre entre la última llamada de margen honrada y la liquidación/re-cobertura de las posiciones tras el default. Durante ese periodo estás desprotegido.

- **10 días hábiles** estándar para netting sets con margen.
- **20 días hábiles** si el netting set tiene más de 5.000 operaciones, o contiene colateral ilíquido / derivados difíciles de reemplazar.
- **Se duplica** si ha habido más de dos disputas de margen que excedieran el MPOR en los últimos dos trimestres.
- **5 días** típico para repos y operaciones compensadas en CCP.

El MPOR es uno de los campos de datos que más breaks genera en producción: depende de atributos contractuales que viven en el sistema de colateral, no en el de trades.

## A.3 Las métricas: EE, EPE, EffEE, EffEPE, PFE, EAD

Esta es la sección que **tienes que dominar hasta poder dibujarla en una pizarra**.

Partimos de la distribución simulada de `E(t)` en cada punto de la rejilla temporal.

| Sigla | Nombre | Definición | Uso |
|---|---|---|---|
| **EE(t)** | Expected Exposure | `E[max(V(t)−C(t), 0)]` — media de la exposición en *t* | Insumo de todo lo demás |
| **PFE(t)** | Potential Future Exposure | Cuantil α (95% o 99%) de la distribución de exposición en *t* | **Límites de crédito**, no capital |
| **Peak PFE** | Max PFE | `max_t PFE(t)` | Límite único por contrapartida |
| **EPE** | Expected Positive Exposure | Media ponderada por tiempo de EE(t) durante el primer año | Paso intermedio |
| **EffEE(t)** | Effective EE | `max( EffEE(t−1), EE(t) )` — versión no decreciente de EE | Corrige el *rollover risk* |
| **EffEPE** | Effective EPE | Media ponderada por tiempo de EffEE durante el primer año (o hasta vencimiento si <1 año) | **Base del capital** |
| **EAD** | Exposure at Default | `α × EffEPE` | Entra en el cálculo de RWA |

### Por qué existe EffEE (pregunta clásica de entrevista)
Si tienes con una contrapartida un rolling de FRAs a 3 meses que renuevas cada trimestre, la EE cae a cero cada vencimiento y el perfil parece decreciente. Pero en la práctica renovarás la posición: el riesgo no desaparece. Al forzar que EffEE sea **no decreciente**, el regulador impide que las operaciones de corto plazo renovables subestimen el capital.

### El factor alpha (α)
`α = 1,4` por defecto regulatorio. Puedes usar estimación propia con **suelo de 1,2** y aprobación supervisora.

α captura lo que un cálculo de EffEPE "estándar" no recoge:
- correlación entre exposiciones de distintas contrapartidas,
- **wrong-way risk general**,
- concentración / falta de granularidad de la cartera,
- error de estimación del propio modelo.

Conceptualmente α ≈ (capital económico calculado con exposición estocástica) / (capital económico calculado con una exposición determinista igual a EPE).

### Relaciones que debes poder verificar como control de calidad
```
EE(t) ≤ PFE_95(t) ≤ PFE_99(t)          para todo t
EffEE(t) ≥ EE(t)                        para todo t
EffEE es monótona no decreciente
EffEPE ≥ EPE
EAD_IMM = α × EffEPE
```
Cualquier violación de estas desigualdades en un fichero de producción es **un bug o un error de datos**, y detectarlo es literalmente el trabajo del bullet "data integrity". Conviértelo en tu primera batería de reglas.

## A.4 Wrong-Way Risk (WWR)

Correlación adversa entre la **exposición** y la **calidad crediticia de la contrapartida**.

- **General WWR**: la exposición aumenta por factores macro que también deterioran a la contrapartida. Ej.: vendes protección de crédito sobre corporates italianos a un banco italiano.
- **Specific WWR**: hay un vínculo legal/estructural directo. Ej.: recibes como colateral acciones de la propia contrapartida o de su matriz; o tienes un total return swap sobre el bono de la contrapartida. El tratamiento regulatorio del specific WWR es punitivo (se trata como si la exposición fuera cierta).
- **Right-way risk**: la correlación es favorable. Ej.: un productor de petróleo que te compra coberturas — si el crudo cae, tu exposición contra él sube pero su solvencia... depende. Cuidado: mucho "right-way" declarado es en realidad wrong-way mal analizado.

El regulador exige identificar, monitorizar y reportar WWR trimestralmente. En la práctica esto se convierte en un **ejercicio de datos**: cruzar exposiciones por factor de riesgo contra sector/país/emisor de la contrapartida y del colateral. Es un caso de uso perfecto para SQL + Python, y es donde un analista de datos aporta valor inmediato.

---

# BLOQUE B — Cómo se calcula la EAD: SA-CCR vs IMM

## B.1 Evolución histórica (contexto que conviene poder recitar)

| Método | Vigencia | Comentario |
|---|---|---|
| Original Exposure Method (OEM) | Legacy | Simplificado, solo bancos pequeños |
| Current Exposure Method (CEM) | Basilea I/II | MtM + add-on por notional. Insensible al netting y al colateral |
| Standardised Method (SM) | Basilea II | Poco usado, eliminado |
| **SA-CCR** | En UE desde jun-2021 (CRR2) | Reemplaza CEM y SM. Estándar por defecto |
| **IMM** | Desde Basilea II, continúa en CRR3 | Modelo interno, requiere aprobación supervisora |

## B.2 SA-CCR (Standardised Approach for CCR)

```
EAD = 1,4 × ( RC + PFE_addon )
```

### Replacement Cost (RC)
- **Sin margen**: `RC = max( V − C , 0 )`
- **Con margen**: `RC = max( V − C , TH + MTA − NICA , 0 )`

El segundo término refleja que, incluso perfectamente colateralizado, puedes acumular exposición hasta el threshold más el MTA antes de que se dispare una llamada.

### Add-on de PFE
```
PFE = multiplicador × AddOn_agregado
multiplicador = min{ 1 ; 0,05 + 0,95 · exp( (V − C) / (2 · 0,95 · AddOn_agregado) ) }
```
El multiplicador reconoce el **sobrecolateral** y el MtM negativo: si estás muy sobrecolateralizado, el add-on se reduce, pero con un **suelo del 5%** (nunca llega a cero).

El `AddOn_agregado` se construye por clases de activo — **tipos de interés, FX, crédito, renta variable, materias primas** — usando:
- **Hedging sets** (dentro de los cuales se permite compensación),
- **Notional ajustado** (notional × factor de duración supervisor para IR/crédito),
- **Delta supervisor** (+1 largo, −1 corto, fórmula tipo Black-Scholes para opciones, con signo para tramos de CDO),
- **Maturity factor** (ajusta por el horizonte: MPOR para carteras con margen, 1 año para las que no),
- **Supervisory factor** (volatilidad prescrita por clase de activo),
- Agregación con correlaciones supervisoras dentro de crédito, equity y commodities.

### Por qué SA-CCR importa aunque el equipo sea de IMM
1. Es el **benchmark obligatorio** contra el que se comparan los resultados IMM (y una fuente constante de preguntas de "por qué difieren tanto").
2. Es la base de la **ratio de apalancamiento** y de las **grandes exposiciones**.
3. Es el suelo cuando el IMM no está aprobado para una cartera concreta.
4. Alimenta el **output floor** de CRR3.

## B.3 IMM (Internal Model Method) — el corazón del puesto

El IMM sustituye la fórmula cerrada por una **simulación Monte Carlo completa del futuro**. Pipeline canónico:

```
[1] Captura de datos de trades y datos estáticos
        ↓
[2] Datos de mercado + calibración de factores de riesgo
        ↓
[3] Generación de escenarios (Risk Factor Evolution)
        ↓
[4] Revaluación de cada trade en cada escenario × cada fecha
        ↓
[5] Agregación: netting → simulación de colateral con MPOR
        ↓
[6] Métricas: EE(t), EffEE(t), EPE, EffEPE, PFE_α(t)
        ↓
[7] Outputs: EAD → RWA | límites | CVA | stress | reporting
        ↓
[8] Controles: backtesting, benchmarking, calidad de datos, atribución
```

### [3] Modelos de evolución de factores de riesgo (nivel "working knowledge")
- **Tipos de interés**: Hull-White de un factor, G2++/Hull-White de dos factores, LMM (Libor Market Model). Hoy con curvas multi-curva (ESTR/SOFR como descuento, curvas de proyección separadas).
- **FX**: movimiento browniano geométrico, a menudo con volatilidad local o estocástica.
- **Renta variable**: GBM, Heston para carteras con opcionalidad relevante.
- **Crédito**: modelos de intensidad (hazard rate) con λ estocástica (CIR).
- **Materias primas**: modelos de reversión a la media (Schwartz).
- **Correlaciones**: descomposición de Cholesky sobre la matriz de correlación, o cópulas si hay estructura de dependencia en colas.
- **Medida**: para **capital** se calibra en medida **real (histórica)**; para **CVA** en medida **riesgo-neutral**. Este es un punto que separa a quien entiende de quien recita.

### [4] El cuello de botella: revaluación
Revaluar 500.000 trades × 5.000 escenarios × 100 fechas = 2,5·10¹¹ valoraciones. Técnicas de mitigación:
- Aproximaciones analíticas y funciones de grid/interpolación,
- **AAD** (Adjoint Algorithmic Differentiation) para sensibilidades,
- **LSMC / American Monte Carlo** para productos cancelables (Bermudas, callables),
- reducción de escenarios, Sobol / quasi-Monte Carlo, GPU.

### [5] Simulación de colateral
Es donde se concentran los errores. Hay que simular, en cada escenario y cada fecha, el saldo de colateral aplicando threshold, MTA, frecuencia de llamada y el desfase del MPOR. Un error de signo o un CSA mal mapeado cambia la EAD en órdenes de magnitud.

### Requisitos cualitativos del IMM (CRR, arts. ~283–294) — memorízalos
- Aprobación supervisora previa; uso obligado en la gestión (**use test**): los outputs deben alimentar límites y capital interno, no solo el reporte regulatorio.
- **Calibración** sobre al menos 3 años de datos históricos, actualizados trimestralmente como mínimo.
- **Calibración de estrés**: hay que calcular EffEPE también con parámetros calibrados sobre un periodo de estrés y usar `max(EffEPE_actual, EffEPE_estrés)` — el análogo del SVaR en mercado.
- **Backtesting** del modelo a múltiples horizontes y múltiples cuantiles, a nivel de factor de riesgo y de cartera.
- **Validación independiente** anual.
- **Stress testing** trimestral y identificación de **wrong-way risk**.
- **Gestión de datos**: linaje, controles, ajustes documentados. Aquí entronca directamente con BCBS 239.

### Errores de datos típicos en producción IMM (tu chuleta de valor inmediato)
| Síntoma | Causa frecuente |
|---|---|
| EE > PFE_95 | Error de agregación o de percentil |
| Salto de EAD sin movimiento de mercado | Alta/baja masiva de trades, o cambio de mapeo de CSA |
| EAD sube al firmar un CSA | Netting set mal asignado; el CSA no se aplicó |
| Perfil de exposición plano | Factor de riesgo sin escenarios (mapeo fallido) |
| Exposición en trades vencidos | Ficheros de trades obsoletos o fecha de negocio mal propagada |
| Divergencia IMM vs SA-CCR súbita | Cambio de perímetro de aprobación, o proxy de curva |
| Colateral con valor cero | Fallo de haircut o de precio de colateral |
| Datos de mercado "pegados" | Feed caído; el sistema reutiliza el último valor válido |

---

# BLOQUE C — CVA y la familia XVA

## C.1 Qué es CVA

**CVA = Credit Valuation Adjustment** = el **valor de mercado del riesgo de contrapartida**. Es la diferencia entre el valor de una cartera con contrapartida libre de riesgo y su valor con la contrapartida real.

```
V_ajustado = V_libre_de_riesgo − CVA
```

### Fórmula (unilateral)
```
CVA = (1 − R) · ∫₀ᵀ  EE*(t) · dQ(t)
```
donde:
- `R` = tasa de recuperación (LGD = 1 − R),
- `EE*(t)` = expected exposure **descontada** y en **medida riesgo-neutral**,
- `Q(t)` = probabilidad de default acumulada riesgo-neutral, derivada de spreads de CDS (o proxies por sector/rating/país cuando no cotiza).

Forma discreta operativa:
```
CVA ≈ (1 − R) · Σᵢ EE*(tᵢ) · [ Q(tᵢ) − Q(tᵢ₋₁) ]
```

**Nota clave**: esta fórmula asume independencia entre exposición y default. Levantar ese supuesto es precisamente modelizar el wrong-way risk.

### Diferencia crítica CVA vs EAD
| | EAD (capital) | CVA (contable/mercado) |
|---|---|---|
| Medida de probabilidad | Real / histórica | Riesgo-neutral |
| PD | Interna (IRB), TTC/PIT | Implícita en CDS spreads |
| Descuento | No aplica igual | Sí, descontado |
| Métrica base | EffEPE | EE descontada |
| Objetivo | Capital regulatorio | Precio y P&L |

Si en una entrevista confundes ambas medidas, se nota inmediatamente. Es probablemente el discriminador conceptual más útil de todo este documento.

## C.2 La familia XVA

| Sigla | Nombre | Qué ajusta |
|---|---|---|
| **CVA** | Credit Valuation Adjustment | Riesgo de default de la contrapartida |
| **DVA** | Debit Valuation Adjustment | Tu propio riesgo de default (controvertido: genera beneficios cuando empeora tu crédito; excluido del capital regulatorio) |
| **FVA** | Funding Valuation Adjustment | Coste de financiar el colateral no remunerado |
| **MVA** | Margin Valuation Adjustment | Coste de financiar el initial margin |
| **ColVA** | Collateral Valuation Adjustment | Diferencias entre remuneración del CSA y la curva de descuento |
| **KVA** | Capital Valuation Adjustment | Coste del capital regulatorio a lo largo de la vida de la operación |

## C.3 Capital por riesgo de CVA bajo CRR3

Esto **cambió el 1 de enero de 2025** y es información que muchos candidatos aún dan mal. Bajo CRR3 (Reglamento (UE) 2024/1623), los enfoques anteriores (avanzado basado en modelo interno y estandarizado antiguo) se sustituyen por tres:

1. **AA-CVA (enfoque alternativo)** — para entidades con nocional de derivados no compensados por debajo del umbral (€100 mm): el requerimiento es el 100% del requerimiento de capital por CCR.
2. **BA-CVA (enfoque básico)** — versión reducida (sin coberturas) o versión completa (reconoce coberturas elegibles).
3. **SA-CVA (enfoque estandarizado)** — basado en **sensibilidades**, con diseño alineado al SA de FRTB (delta y vega, buckets, ponderaciones y correlaciones supervisoras). **Requiere aprobación supervisora** y un desk de CVA con capacidad de cálculo de sensibilidades.

Puntos que conviene tener claros:
- La UE mantiene las **exenciones de CVA** (contrapartidas no financieras, fondos de pensiones, soberanos, intragrupo) — una divergencia notoria respecto a Basilea. CRR3 añade **obligación de reportar** las operaciones exentas.
- Los requerimientos de CVA se aplican **desde el 1-ene-2025**, a diferencia de FRTB.
- **FRTB (riesgo de mercado) se ha diferido al 1 de enero de 2027** en la UE mediante acto delegado, aunque el **reporting** de FRTB aplica desde 2025.

---

# BLOQUE D — El marco regulatorio y su impacto en los DATOS

## D.1 Mapa institucional

```
BCBS (Comité de Basilea)  →  estándares, NO son ley
        ↓ transposición
UE:  CRR (Reglamento 575/2013) + CRD IV      [directamente aplicable]
     → CRR2 (2019/876) + CRD V               [SA-CCR desde jun-2021]
     → CRR3 (2024/1623) + CRD VI             [aplicable desde 1-ene-2025]
        ↓ desarrollo técnico
EBA: RTS / ITS / Guidelines / COREP-FINREP
        ↓ supervisión
BCE (MUS) para entidades significativas — Santander lo es
        ↓
Banco de España para las menos significativas
```

Otras normas que tocan CCR:
- **EMIR**: obligación de compensación en CCP, requisitos de margen para no compensados (UMR), reporting de derivados.
- **Grandes exposiciones** (Parte Cuarta CRR): usa EAD de SA-CCR.
- **Ratio de apalancamiento**: usa SA-CCR.
- **Output floor** (CRR3, art. 465): los RWA por modelos internos no pueden bajar del X% de los RWA estandarizados. Se escalona: 50% (2025), 55% (2026), 60% (2027), 65% (2028), 70% (2029), **72,5% desde 2030**. Impacto directo: aunque tu IMM dé una EAD baja, el SA-CCR sigue mandando en el suelo, lo que obliga a **calcular ambos siempre** y a reconciliarlos.

### Artículos del CRR que conviene ubicar
- **Arts. 274–280f**: SA-CCR.
- **Arts. 283–294**: Método de Modelos Internos (IMM), incluidos requisitos de calibración de estrés, backtesting y validación.
- **Art. 291**: wrong-way risk.
- **Título VI de la Parte Tercera**: riesgo de ajuste de valoración del crédito (CVA).

## D.2 BCBS 239 — el principio que define el 40% de este puesto

**Título completo**: *Principles for effective risk data aggregation and risk reporting* (BCBS 239, enero 2013). Obligatorio para G-SIBs desde 2016. **Santander es G-SIB**, así que aplica en pleno.

### Los 14 principios en 4 bloques

**I. Gobernanza e infraestructura**
1. **Gobernanza** — el consejo es responsable; hay roles y responsabilidades definidos.
2. **Arquitectura de datos e infraestructura IT** — diseñada para soportar la agregación de riesgos, también en crisis.

**II. Capacidades de agregación de datos de riesgo**
3. **Exactitud e integridad** — datos precisos y fiables; agregación **automatizada** para minimizar el error manual; conciliación con otras fuentes (contabilidad incluida).
4. **Completitud** — capturar **todos** los datos materiales de riesgo del grupo, por línea de negocio, entidad legal, tipo de activo, región.
5. **Puntualidad** — generar los datos agregados **a tiempo**, incluyendo situaciones de estrés.
6. **Adaptabilidad** — poder responder a peticiones *ad hoc* y a nuevos requerimientos sin reconstruir el sistema.

**III. Prácticas de reporting**
7. **Exactitud** del reporte y conciliación con los datos fuente.
8. **Comprehensividad** — cubrir todas las áreas materiales de riesgo.
9. **Claridad y utilidad** — el reporte debe servir para decidir, no para archivar.
10. **Frecuencia** — ajustada al tipo de riesgo y aumentable en estrés.
11. **Distribución** — a las personas adecuadas, con confidencialidad.

**IV. Revisión supervisora**
12. **Revisión** por el supervisor. 13. **Medidas correctoras**. 14. **Cooperación home/host**.

### Traducción operativa: qué te van a pedir realmente

BCBS 239 no es un documento teórico; en el día a día se convierte en estas exigencias concretas:

| Principio | Lo que tienes que construir |
|---|---|
| Exactitud e integridad | Controles automáticos de DQ con umbrales; reconciliación front-office ↔ riesgo ↔ finanzas; log de todos los ajustes manuales con aprobador y justificación |
| Completitud | Control de cobertura: nº de trades/nocional en el motor vs sistema fuente; identificación de entidades o productos excluidos y su materialidad |
| Puntualidad | SLA de disponibilidad del dato; monitorización de tiempos de proceso; plan para cierre acelerado en estrés |
| Adaptabilidad | Capacidad de responder "dame la exposición a este sector a fecha X" en horas, no semanas |
| Trazabilidad (linaje) | Poder recorrer **cada número del informe hacia atrás hasta el trade y el dato de mercado** que lo originó |

Conceptos asociados que debes manejar con soltura: **golden source**, **data ownership / data steward / CDO**, **data dictionary**, **critical data elements (CDEs)**, **umbrales de materialidad**, **aging de breaks**, **audit trail**.

Complemento actual imprescindible: la **Guía del BCE sobre agregación efectiva de datos de riesgo y reporting de riesgos (RDARR, 2024)**, que endureció las expectativas tras constatar que ningún banco cumplía plenamente BCBS 239 más de una década después. Si citas la guía RDARR del BCE en una entrevista, señalas que estás al día.

---

# BLOQUE E — Exposure decomposition, concentración y tendencia

Este es el bullet 1 de la oferta. Vamos a hacerlo concreto.

## E.1 Descomposición por dimensiones (el "slice and dice")

Descomponer EAD / PFE / EPE por:

- **Contrapartida** y grupo económico (¡ojo con la consolidación de grupos!)
- **Rating** interno y externo, y **PD bucket**
- **Sector** (NACE/GICS) y **país** de riesgo
- **Producto / clase de activo** (IR, FX, equity, crédito, commodities, SFT)
- **Netting set** y existencia/ausencia de **CSA**
- **Compensado (CCP) vs bilateral**
- **Bucket de vencimiento** (0-1a, 1-5a, >5a)
- **Divisa**, **desk / línea de negocio**, **entidad legal**
- **Tipo de colateral** (cash, govies, corporates, equity)

Cada una de estas dimensiones es una **join key hacia un sistema distinto** — y por tanto un punto potencial de break. Ahí está el trabajo.

## E.2 Descomposición del *movimiento* (attribution)

Más valioso que el nivel es explicar la **variación**. Descomposición típica de ΔEAD entre dos fechas:

```
ΔEAD = efecto NUEVOS TRADES
     + efecto VENCIMIENTOS / CANCELACIONES
     + efecto MERCADO (movimiento de factores de riesgo)
     + efecto COLATERAL (cambios de saldo, haircut, elegibilidad)
     + efecto NETTING (nuevos CSAs, cambios de perímetro legal)
     + efecto METODOLOGÍA / CALIBRACIÓN
     + residuo (no explicado)  ← este debe ser pequeño y vigilado
```

Implementación práctica: recalcular con "step-by-step revaluation" (cambias un factor cada vez manteniendo el resto fijo). El **orden importa** (efectos de interacción), así que documenta la convención y vigila el residuo. Un residuo creciente es una alarma de calidad de datos.

## E.3 Contribución marginal e incremental

- **Exposición incremental**: cuánto sube la EAD del netting set al añadir un trade nuevo. Es lo que se usa para **pricing** y para **consumo de límites**.
- **Contribución marginal / asignación de Euler**: repartir la EPE total del netting set entre los trades de forma que las partes sumen el total. Base de la asignación de capital a desks.

## E.4 Métricas de concentración

| Métrica | Fórmula | Interpretación |
|---|---|---|
| **Top-N share** | Σ top-N EAD / EAD total | La más intuitiva para el comité |
| **HHI** | Σ wᵢ² con wᵢ = EADᵢ/EAD total | 1/HHI = "número efectivo" de contrapartidas |
| **Ratio de concentración CRₙ** | igual que Top-N pero en % | Comparabilidad temporal |
| **Gini / curva de Lorenz** | área entre Lorenz y diagonal | Desigualdad de la distribución |
| **Entropía de Shannon** | −Σ wᵢ ln wᵢ | Alternativa a HHI, más sensible a la cola |

Un HHI de 0,08 significa ~12 contrapartidas efectivas: si tienes 3.000 contrapartidas en cartera, eso es una señal de concentración severa que ningún promedio te habría mostrado.

## E.5 Análisis de tendencia aplicado
Ver Bloque F.4 para la maquinaria estadística. Las preguntas de negocio que resuelve:
- ¿La EAD del portfolio crece de forma sostenida o es ruido?
- ¿Se está deteriorando la cobertura de colateral?
- ¿Se está alargando el vencimiento medio de la cartera?
- ¿Aumentan los breaks de reconciliación mes a mes?
- ¿Se agrupan las excepciones de backtesting en el tiempo?

---

# BLOQUE F — Estadística aplicada

## F.1 Distribuciones: qué son y dónde aparecen en riesgo

### Discretas

| Distribución | Parámetros | Descripción | Dónde aparece en CCR |
|---|---|---|---|
| **Bernoulli** | p | Un ensayo, éxito/fracaso | Default sí/no en un horizonte |
| **Binomial** | n, p | Nº de éxitos en n ensayos independientes | **Número de excepciones en backtesting** — base del test de Kupiec |
| **Poisson** | λ | Nº de eventos en un intervalo; media = varianza | Llegada de eventos raros: defaults, disputas de margen, incidencias de datos |
| **Binomial negativa** | r, p | Como Poisson pero con **sobredispersión** (varianza > media) | Conteos reales de incidencias — casi siempre sobredispersos; usar esta antes que Poisson |
| **Geométrica** | p | Nº de ensayos hasta el primer éxito | Tiempo hasta el primer break |

### Continuas

| Distribución | Forma | Uso típico |
|---|---|---|
| **Normal** | Simétrica, colas finas | Retornos logarítmicos (aproximación), tipos de interés en modelos Gaussianos (Hull-White, Bachelier), errores de modelo |
| **Log-normal** | Asimétrica derecha, soporte >0 | Precios bajo GBM; el log es normal |
| **t de Student** | Simétrica, **colas pesadas**, parámetro ν | Retornos financieros reales; ν≈4-6 empíricamente. Menor ν → colas más gruesas |
| **Chi-cuadrado** | Asimétrica, >0 | Suma de normales al cuadrado; **estadísticos de contraste** (Mahalanobis, bondad de ajuste, Ljung-Box) |
| **F de Snedecor** | >0 | Cociente de varianzas; ANOVA, contraste conjunto en regresión |
| **Exponencial** | Sin memoria, >0 | **Tiempo hasta default** con hazard rate constante: `S(t) = exp(−λt)` |
| **Gamma** | Flexible, >0 | Generalización de la exponencial; tiempos de espera, severidades |
| **Weibull** | >0, hazard monótono | Análisis de supervivencia con hazard creciente/decreciente |
| **Beta** | Soporte [0,1] | **Tasas de recuperación (LGD)** — el uso canónico |
| **Pareto / GPD** | Cola potencial | **Teoría de valores extremos**: excesos sobre umbral |
| **Cauchy** | Sin media ni varianza | Contraejemplo pedagógico; útil para entender por qué la media no siempre existe |
| **Mixtura de normales** | Multimodal / colas gruesas | Regímenes de mercado (calma vs estrés) |
| **NIG / Variance-Gamma** | Asimétrica, colas pesadas | Modelos de saltos, opciones |

### La distribución de la exposición en CCR
No es ninguna de las anteriores en forma pura. Es:
- **no negativa** por construcción,
- con **masa puntual en cero** (todos los escenarios donde el netting set vale negativo),
- **fuertemente asimétrica a la derecha**,
- **multimodal** con frecuencia (por efecto de flujos, vencimientos y thresholds de colateral).

Consecuencia práctica: **no apliques media/desviación típica ingenuamente**. Usa cuantiles empíricos, y si tienes que ajustar una paramétrica, hazlo condicionando a `E > 0`.

### Conceptos transversales
- **Momentos**: media, varianza, **asimetría (skewness)**, **curtosis**. Curtosis en exceso > 0 = colas más pesadas que la normal (leptocúrtica).
- **Colas pesadas**: la probabilidad de eventos extremos decae lentamente. En riesgo, ignorarlo es el error clásico.
- **Cópulas**: separan las marginales de la estructura de dependencia. Gaussiana (sin dependencia de cola), **t** (dependencia de cola simétrica), **Gumbel** (cola superior), **Clayton** (cola inferior). Relevante en CCR para correlacionar defaults y factores de mercado — y la cópula Gaussiana es literalmente la que falló en 2008 con los CDOs.
- **Teoría de Valores Extremos (EVT)**: dos enfoques — *block maxima* (→ GEV) y *peaks-over-threshold* (→ GPD). Herramienta correcta cuando el interés está en el cuantil 99,9%.

### Contrastes de bondad de ajuste

| Test | H₀ | Fortaleza | Debilidad |
|---|---|---|---|
| **Shapiro-Wilk** | Normalidad | Muy potente para n pequeño | n < 5.000 |
| **Jarque-Bera** | Normalidad (vía skew y kurtosis) | Rápido, interpretable | Asintótico; poco fiable con n pequeño |
| **Kolmogorov-Smirnov** | F = F₀ | General | Poco potente **en colas**; si estimas parámetros hay que usar Lilliefors |
| **Anderson-Darling** | F = F₀ | **Pondera más las colas** → preferible en finanzas | Valores críticos dependen de la distribución |
| **Cramér-von Mises** | F = F₀ | Equilibrado | Menos usado |

> **Advertencia que debes saber verbalizar**: con n = 500.000 registros, *todos* los tests de normalidad rechazan H₀, porque detectan desviaciones irrelevantes. Con muestras grandes, sustituye el p-valor por **QQ-plots y tamaño del efecto**. Decir esto en una entrevista te distingue del candidato que memorizó la lista de tests.

## F.2 Métodos de detección de outliers

Organizados por familia. **Regla previa**: en datos de riesgo, un outlier **no es basura por defecto** — puede ser el dato más importante del fichero. Clasifica siempre antes de actuar.

### F.2.1 Taxonomía de anomalías
- **Puntual**: un registro individual anómalo (una EAD de 10.000 millones).
- **Contextual**: normal en general, anómalo en su contexto (exposición FX alta... un domingo).
- **Colectiva**: cada punto es normal pero el conjunto no (200 trades con exactamente el mismo nocional).

### F.2.2 Univariantes paramétricos

**Z-score**: `z = (x − μ) / σ`, marcar si `|z| > 3`.
- *Supone normalidad*. Falla con asimetría (siempre en exposición).
- **No robusto**: el propio outlier infla μ y σ → *masking* (el outlier se esconde a sí mismo) y *swamping* (arrastra a puntos buenos).
- Veredicto: **no lo uses solo** en datos financieros.

**Z-score modificado (Iglewicz-Hoaglin)**:
```
Mᵢ = 0,6745 · (xᵢ − mediana) / MAD
```
con `MAD = mediana(|xᵢ − mediana|)`. Umbral típico `|M| > 3,5`. El 0,6745 hace que MAD sea consistente con σ bajo normalidad.
- **Robusto** (punto de ruptura 50%). Debería ser tu **default univariante**.
- Ojo: si más del 50% de los datos son idénticos, MAD = 0 y el método revienta. Usa entonces desviación absoluta media o Qₙ.

**Regla de Tukey (IQR)**:
```
Valla interna: [Q1 − 1,5·IQR ,  Q3 + 1,5·IQR]
Valla externa: [Q1 − 3,0·IQR ,  Q3 + 3,0·IQR]   ("far out")
```
- No paramétrico, robusto, visual (boxplot).
- Con distribuciones muy asimétricas marca demasiados falsos positivos por la derecha. Solución: **boxplot ajustado** de Hubert-Vandervieren, que incorpora el medcouple (medida robusta de asimetría), o aplicar Tukey sobre `log(x)`.

**Test de Grubbs**: detecta **un** outlier, asume normalidad. Iterarlo es peligroso (masking).

**Tietjen-Moore**: extensión a *k* outliers, pero *k* debe fijarse a priori.

**Generalized ESD (Rosner)**: detecta **hasta r** outliers sin fijar el número exacto, controlando el error de tipo I. **Es la opción correcta** cuando quieres un test formal sobre datos aproximadamente normales. Base del popular *Seasonal Hybrid ESD* para series temporales.

**Test Q de Dixon**: muestras pequeñas (n < 30). Poco relevante en big data.

**Criterio de Chauvenet**: heurístico y sin control de tipo I. Evítalo.

### F.2.3 Estimadores robustos de escala (la alternativa a eliminar puntos)
- **MAD**: robusto pero ineficiente (37% de eficiencia bajo normalidad).
- **Sₙ y Qₙ (Rousseeuw-Croux)**: robustos y más eficientes; Qₙ alcanza ~82%. No requieren simetría.
- **Media recortada / winsorizada**: limitas el efecto sin borrar el dato.
- **M-estimadores de Huber**: ponderan a la baja las observaciones extremas en lugar de excluirlas.
- **Biweight midvariance**: escala robusta con buena eficiencia.

> Estrategia preferible en riesgo: **robustecer el estimador** en vez de eliminar la observación. Eliminar datos deja huella y hay que justificarla ante auditoría (BCBS 239, principio 3).

### F.2.4 Multivariantes

**Distancia de Mahalanobis**:
```
D²(x) = (x − μ)ᵀ Σ⁻¹ (x − μ)
```
Bajo normalidad multivariante, `D² ~ χ²_p`. Umbral: cuantil 97,5% o 99% de χ² con p grados de libertad.
- Detecta outliers *en la estructura de correlación*: un punto puede ser normal en cada variable por separado y anómalo en conjunto. Ejemplo en CCR: nocional normal + vencimiento normal + EAD normal, pero la combinación de los tres es imposible.
- **No robusto**: μ y Σ los contamina el propio outlier.

**Mahalanobis robusta con MCD** (Minimum Covariance Determinant): estima μ y Σ sobre el subconjunto de h observaciones con menor determinante de covarianza. **Es la versión que debes usar.** Implementación: `sklearn.covariance.MinCovDet`.

**PCA + error de reconstrucción**: proyectas a k componentes, reconstruyes, mides el error (estadístico **SPE/Q**) y complementas con **Hotelling T²** dentro del subespacio. Muy útil para series de curvas de tipos (las 3 primeras PC explican nivel, pendiente y curvatura ~99%): un movimiento con SPE alto es un dato de mercado sospechoso.

### F.2.5 Métodos de machine learning / no paramétricos

| Método | Idea | Cuándo usarlo | Limitaciones |
|---|---|---|---|
| **Isolation Forest** | Los anómalos se aíslan con pocas particiones aleatorias | Alta dimensión, grandes volúmenes, sin supuestos distribucionales. **El caballo de batalla para datos tabulares de riesgo** | Requiere fijar `contamination`; sesgo hacia anomalías globales |
| **LOF** (Local Outlier Factor) | Compara la densidad local del punto con la de sus vecinos | Cuando hay **clusters de densidad distinta** (p.ej. contrapartidas grandes vs pequeñas) | O(n²) sin indexación; sensible a `k` |
| **DBSCAN** | Clustering por densidad; los puntos "noise" son outliers | Estructura de clusters con formas arbitrarias | Sensible a `eps`; mal en alta dimensión |
| **One-Class SVM** | Frontera que envuelve los datos normales | Datos limpios de entrenamiento | Muy sensible a `nu` y `gamma`; escala mal |
| **kNN distance** | Distancia al k-ésimo vecino | Baseline simple e interpretable | Coste computacional |
| **Elliptic Envelope** | Ajusta una Gaussiana robusta | Datos aproximadamente elípticos | Supuesto fuerte |
| **HBOS** | Histogramas por variable, asume independencia | Extremadamente rápido, muy interpretable | Ignora correlaciones |
| **ECOD / COPOD** | Basados en la función de distribución empírica / cópulas | **Sin hiperparámetros, rápidos, explicables por dimensión** — excelentes en entornos regulados | Menor potencia con interacciones complejas |
| **Autoencoder** | Error de reconstrucción de una red neuronal | Patrones complejos, mucho volumen | Caja negra: **problema serio en un entorno supervisado** |

> **Consideración de gobernanza que debes mencionar**: en riesgo regulado, un método explicable con 90% de potencia vence a una caja negra con 95%. Cuando el supervisor pregunte por qué se marcó un registro, "el autoencoder lo dijo" no es una respuesta admisible. Por eso ECOD, Isolation Forest y las reglas de negocio dominan en producción.

### F.2.6 Series temporales y streaming
- **STL + análisis de residuos**: descompón en tendencia, estacionalidad y resto; aplica GESD/MAD sobre el residuo. Evita marcar como anómalo el pico estacional de cierre de trimestre.
- **Cartas de control**:
  - **Shewhart** (±3σ): saltos grandes y súbitos.
  - **CUSUM**: suma acumulada de desviaciones — detecta **desplazamientos pequeños y persistentes**. Ideal para "la calidad del dato se está degradando poco a poco".
  - **EWMA**: media móvil exponencial — intermedio, con memoria ajustable por λ.
- **Residuos de ARIMA / Prophet**: modelas la dinámica esperada y buscas anomalías en lo que sobra.
- **Detección de puntos de cambio**: PELT, segmentación binaria, Bayesian Online Changepoint Detection.
- **Matrix Profile**: búsqueda de *discords* (subsecuencias anómalas) en series largas.

### F.2.7 Reglas de negocio (la familia más infravalorada)
En un puesto de *data integrity* de CCR, **el 70% de los hallazgos reales vienen de aquí**, no del machine learning:

```sql
-- Batería mínima de controles sobre el fichero de exposición
EE > PFE_95                       -- imposible
EffEE(t) < EffEE(t-1)             -- viola monotonía
EAD < RC                          -- imposible bajo SA-CCR
EAD <= 0 AND notional > 0         -- sospechoso
maturity_date < business_date     -- trade vencido activo
netting_set_id IS NULL            -- trade huérfano
csa_flag = 'Y' AND collateral = 0 -- CSA sin colateral
mtm = LAG(mtm) OVER (...) durante N días  -- dato pegado
ABS(ead / LAG(ead) - 1) > 0,5     -- salto diario >50%
COUNT(*) OVER (PARTITION BY trade_id) > 1  -- duplicados
currency NOT IN (lista maestra)   -- código inválido
```

Añade la **ley de Benford** sobre el primer dígito de nocionales para detectar datos fabricados o mal capturados: es un contraste barato y sorprendentemente eficaz.

### F.2.8 Trampas metodológicas que debes conocer
1. **Masking / swamping**: un outlier oculta a otro; o arrastra a puntos válidos. Solución: métodos robustos o secuenciales tipo GESD.
2. **Multiplicidad**: con 200 variables y α=0,05, esperas ~10 falsos positivos por puro azar. Controla la **FDR (Benjamini-Hochberg)**.
3. **Outlier ≠ error**: clasifica siempre en (a) error de dato, (b) extremo legítimo, (c) cambio de régimen, (d) fallo del modelo. La acción es distinta en cada caso.
4. **Trazabilidad**: cada exclusión o ajuste debe quedar registrado con motivo, autor y fecha. Es requisito BCBS 239, no una buena práctica opcional.
5. **En riesgo, la cola es la señal.** Un sistema que "limpia" los extremos está destruyendo precisamente la información que justifica su existencia.

## F.3 Cómo elegir el método (árbol de decisión)

```
¿Hay una regla de negocio que lo determine?
    SÍ → regla determinista. Fin.
    NO ↓
¿Los datos son univariantes?
    SÍ → ¿aproximadamente simétricos?
             SÍ → GESD (formal) o z-score modificado (MAD)
             NO → Tukey sobre log(x), o boxplot ajustado (medcouple)
    NO ↓
¿Importan las correlaciones entre variables?
    SÍ → Mahalanobis robusta (MCD) si p es moderado
         PCA + SPE/T² si p es alto y hay estructura factorial
    NO ↓
¿Alta dimensión, gran volumen, sin supuestos?
    SÍ → Isolation Forest (default) o ECOD (si prima explicabilidad)
         LOF si hay clusters de densidad heterogénea
    NO ↓
¿Es una serie temporal?
    SÍ → STL + GESD sobre residuos; CUSUM/EWMA para deriva lenta;
         PELT para cambios estructurales
```

## F.4 Tests de tendencia

### F.4.1 Antes de testear: el diagnóstico
1. **Grafica la serie.** Siempre. Ningún test sustituye a mirar.
2. **Descompón** (STL) en tendencia, estacionalidad y residuo.
3. **Comprueba autocorrelación**: ACF/PACF, test de **Ljung-Box**. Esto condiciona todo lo demás: la autocorrelación positiva **infla la tasa de falsos positivos** de casi cualquier test de tendencia.
4. **Distingue tendencia determinista de raíz unitaria** — no son lo mismo y el tratamiento difiere.

### F.4.2 Tests paramétricos

**Regresión OLS sobre el tiempo**: `yₜ = α + β·t + εₜ`, contrastar `H₀: β = 0` con el estadístico t.
- Supone residuos independientes, homocedásticos y aproximadamente normales.
- Si hay autocorrelación → errores estándar **Newey-West (HAC)**, o GLS / Prais-Winsten.
- Ventaja: da directamente la **magnitud** de la tendencia y su intervalo de confianza.
- Debilidad: **muy sensible a outliers**, que es justo lo que abunda en datos de riesgo.

### F.4.3 Tests no paramétricos (los que realmente usarás)

**Mann-Kendall** — el estándar de facto para tendencia monótona.
```
S = Σᵢ Σⱼ>ᵢ  sgn(xⱼ − xᵢ)
```
- H₀: no hay tendencia monótona. S positivo → creciente.
- Para n > 10, S se aproxima por una normal con varianza conocida (con corrección por empates).
- **Ventajas**: no asume distribución, es robusto a outliers, admite valores faltantes y datos censurados.
- **Supuesto crítico**: independencia serial. Si no se cumple, **el test es demasiado optimista**.

**Correcciones por autocorrelación** (imprescindible saber que existen):
- **Hamed & Rao (1998)**: corrige la varianza de S usando la autocorrelación de los rangos. La más recomendable.
- **Yue & Wang (2004)**: corrección alternativa por varianza.
- **Pre-whitening (PW)** y **TFPW (Trend-Free Pre-Whitening, Yue et al. 2002)**: eliminas la AR(1) antes del test. Cuidado: el pre-whitening simple **reduce la potencia** y puede eliminar parte de la tendencia; TFPW lo mitiga.

**Mann-Kendall estacional (Hirsch-Slack)**: aplica MK dentro de cada "estación" (mes, trimestre) y agrega. Necesario si tus datos de riesgo tienen patrón de cierre trimestral (que lo tienen: *window dressing* de fin de trimestre es real).

**Estimador de pendiente de Theil-Sen**: mediana de todas las pendientes por pares `(xⱼ−xᵢ)/(j−i)`.
- **Complemento natural de Mann-Kendall**: MK dice *si* hay tendencia, Sen dice *cuánta*.
- Punto de ruptura ~29%: mucho más robusto que OLS.
- Los intervalos de confianza de Sen se derivan de la distribución de S.

**Rho de Spearman frente al tiempo**: correlación de rangos. Similar en potencia a MK, más conocido.

**Test de Cox-Stuart**: divide la serie en dos mitades, empareja observaciones y aplica un test de signos. Muy simple, potencia moderada, útil como comprobación rápida.

**Test de rachas de Wald-Wolfowitz**: contrasta aleatoriedad; detecta patrones no monótonos.

### F.4.4 Cambios estructurales (no toda "tendencia" es tendencia)

Una serie con un **salto de nivel** puede dar un Mann-Kendall significativo aunque no haya tendencia gradual alguna. Distinguirlos es fundamental:

| Test | Qué detecta | Nota |
|---|---|---|
| **Pettitt** | Un único punto de cambio, no paramétrico | El más usado como acompañante de MK |
| **Buishand Range / SNHT** | Cambio de nivel | Asumen normalidad |
| **Chow** | Ruptura en fecha **conocida** | Perfecto para "el día que cambió la metodología" |
| **Quandt-Andrews (supF)** | Ruptura en fecha desconocida | Barrido sobre todas las fechas candidatas |
| **Bai-Perron** | **Múltiples** rupturas | El más completo |
| **CUSUM / MOSUM de residuos** | Inestabilidad de parámetros | Visual y monitorizable en continuo |

### F.4.5 Estacionariedad vs tendencia

| Test | H₀ | H₁ |
|---|---|---|
| **ADF** (Dickey-Fuller aumentado) | Raíz unitaria (no estacionaria) | Estacionaria (o estacionaria en tendencia) |
| **KPSS** | Estacionaria (o en tendencia) | Raíz unitaria |
| **Phillips-Perron** | Raíz unitaria | Robusto a heterocedasticidad |

**Úsalos en pareja**, porque las hipótesis nulas son opuestas:

| ADF | KPSS | Conclusión |
|---|---|---|
| Rechaza | No rechaza | Estacionaria ✔ |
| No rechaza | Rechaza | Raíz unitaria → diferenciar |
| No rechaza | No rechaza | Muestra poco informativa |
| Rechaza | Rechaza | Estacionaria en tendencia → eliminar tendencia, no diferenciar |

**Trampa clásica**: diferenciar una serie estacionaria en tendencia introduce una estructura MA espuria y arruina el modelo. Saber esto vale más que memorizar diez tests.

### F.4.6 Flujo de trabajo recomendado

```
1. Graficar y descomponer (STL)
2. Ljung-Box → ¿autocorrelación?
3. Pettitt / Bai-Perron → ¿punto de cambio? (si sí, analiza por segmentos)
4. Mann-Kendall (con corrección Hamed-Rao si hay AC)
   + Seasonal MK si hay estacionalidad
5. Theil-Sen → magnitud e intervalo de confianza
6. Contraste con OLS + HAC como comprobación cruzada
7. Interpretación de NEGOCIO: ¿la magnitud es materialmente relevante?
```

> Un p-valor de 0,001 sobre una tendencia de +0,02% anual en la EAD es estadísticamente significativo e **irrelevante para el negocio**. Reportar significación sin magnitud es el error más común en analítica de riesgos, y saber señalarlo te posiciona como senior.

## F.5 Backtesting y stress testing (el tercer bullet de la oferta)

### Backtesting de modelos IMM
No es el backtesting de VaR (una serie, un cuantil). Los supervisores exigen contrastar **múltiples horizontes** (1d, 1s, 2s, 1m, 3m, 6m, 1a, 2a) y **múltiples cuantiles**, a nivel de **factor de riesgo**, de **trade representativo** y de **netting set**.

Metodología central:
1. Congela la cartera en una fecha *t₀*.
2. Genera la distribución predicha de exposición en *t₀ + h*.
3. Observa el valor realizado.
4. Calcula el **PIT** (Probability Integral Transform): `uᵢ = F_predicha(realizado)`. Si el modelo es correcto, los `uᵢ ~ Uniforme(0,1)`.
5. Contrasta la uniformidad: **Kolmogorov-Smirnov**, **Anderson-Darling**, o **test de Berkowitz** (transforma a normal y contrasta media, varianza y autocorrelación conjuntamente — más potente).

Tests de cobertura para excepciones:
- **Kupiec POF** (cobertura incondicional): ¿el *número* de excepciones es coherente con el nivel de confianza? Basado en la binomial, ratio de verosimilitudes ~ χ²(1).
- **Christoffersen**: cobertura incondicional + **independencia** (las excepciones no deben agruparse) → test conjunto de cobertura condicional, χ²(2).
- **Traffic light** de Basilea: zonas verde / ámbar / roja según el número de excepciones.

**Problema técnico que conviene saber verbalizar**: con horizontes largos las ventanas se **solapan**, por lo que las observaciones no son independientes y los p-valores estándar están sesgados. Solución práctica: bootstrap por bloques o ajuste del tamaño muestral efectivo.

### Stress testing en CCR
- **Análisis de sensibilidad**: mover un factor cada vez (curva +100pb, FX ±20%, vol +50%).
- **Escenarios históricos**: Lehman (sep-2008), crisis del euro (2011-12), COVID (mar-2020), crisis de gilts/LDI en Reino Unido (sep-2022), SVB/Credit Suisse (mar-2023).
- **Escenarios hipotéticos**: definidos por el comité de riesgos.
- **Reverse stress testing**: partir de un resultado inaceptable (p.ej. pérdida > X) y encontrar qué escenario lo produce.
- **Estrés específico de WWR**: shockar simultáneamente el factor de mercado y el spread de crédito de la contrapartida.
- **Estrés de concentración**: default simultáneo de las N mayores contrapartidas.

Requisito regulatorio: al menos **trimestral**, con cobertura de todas las contrapartidas y con escalado al comité.

---

# BLOQUE G — Big Data y SQL para riesgo

## G.1 Por qué el stack big data en CCR

Órdenes de magnitud reales de un banco grande: ~10⁶ trades, ~10³–10⁴ factores de riesgo, ~5.000 escenarios, ~100 fechas. El cubo de exposición pesa terabytes y se regenera **cada día**. De ahí Hive/Spark.

## G.2 Hive

- SQL sobre HDFS. El **metastore** guarda esquemas y ubicaciones.
- **Tabla managed vs external**: la external no borra los datos al hacer DROP. En riesgo, casi siempre external (los datos son el activo).
- **Particionado**: clave para el rendimiento. En CCR el particionado natural es `business_date` (y a veces `legal_entity`).
- **Bucketing**: distribución por hash de una columna (`counterparty_id`) para acelerar joins.
- `MSCK REPAIR TABLE` / `ALTER TABLE ADD PARTITION`: sincronizar el metastore cuando llegan particiones nuevas.
- Motor de ejecución: MapReduce (legacy) → Tez → Spark.

## G.3 Spark — los conceptos que se preguntan

- **API**: RDD (bajo nivel) → **DataFrame / Dataset** (usa el optimizador). Trabaja siempre con DataFrames o Spark SQL.
- **Catalyst**: optimizador de consultas (reescritura lógica, pushdown de predicados, poda de columnas). **Tungsten**: gestión de memoria y generación de código.
- **Evaluación perezosa**: las transformaciones construyen un DAG; solo las **acciones** (`count`, `collect`, `write`) lo ejecutan.
- **Shuffle**: redistribución de datos entre ejecutores. Es la operación cara. Lo provocan `groupBy`, `join`, `distinct`, `repartition`.
- **Estrategias de join**:
  - **Broadcast hash join**: replica la tabla pequeña a todos los ejecutores. Rapidísimo. Úsalo para dimensiones (contrapartidas, ratings, países).
  - **Sort-merge join**: el default para tablas grandes; implica shuffle.
  - **Shuffle hash join**: alternativa en casos concretos.
- **Data skew**: en CCR **es el problema garantizado**. Unas pocas contrapartidas (una CCP, un banco sistémico) concentran el 40% de los trades. Al hacer `join`/`groupBy` por `counterparty_id`, una partición recibe una fracción enorme de los datos y una única tarea bloquea el job entero.
  - Soluciones: **salting** (añadir sufijo aleatorio a la clave y agregar en dos fases), **AQE** (Adaptive Query Execution, que divide particiones sesgadas automáticamente desde Spark 3), separar las claves calientes y procesarlas aparte.
- **Parámetros que debes poder discutir**: `spark.sql.shuffle.partitions` (200 por defecto — casi siempre mal calibrado), memoria y núcleos de ejecutor, `spark.sql.adaptive.enabled`, `spark.sql.autoBroadcastJoinThreshold`.
- **cache() / persist()**: útil solo si el DataFrame se reutiliza varias veces. Cachear a lo loco provoca *spilling* a disco.
- **UDFs**: las UDF de Python son lentas (serialización fila a fila). Usa funciones nativas de Spark SQL o **pandas UDF (Arrow)** — típicamente 10-100× más rápidas.

## G.4 Formatos de fichero

| Formato | Tipo | Cuándo |
|---|---|---|
| **Parquet** | Columnar | **Default analítico.** Compresión, estadísticas min/max por row group → *predicate pushdown*, poda de columnas |
| **ORC** | Columnar | Similar, más ligado al ecosistema Hive; índices más ricos |
| **Avro** | Por filas | Ingesta y streaming; excelente evolución de esquema |
| **Delta Lake / Iceberg / Hudi** | Table format sobre Parquet | **ACID, time travel, MERGE, evolución de esquema.** El *time travel* es enormemente valioso en riesgo: reproducir el reporte tal como se calculó en una fecha pasada es un requisito de auditoría |
| CSV/JSON | Texto | Solo intercambio. Nunca para almacenamiento analítico |

## G.5 Modelado de datos para riesgo

- **Esquema en estrella**: tabla de hechos (exposiciones diarias) + dimensiones (contrapartida, producto, fecha, entidad legal).
- **SCD tipo 2** (Slowly Changing Dimensions): la dimensión guarda historia con `valid_from` / `valid_to`. **Crítico**: si una contrapartida cambia de rating hoy, el reporte de hace seis meses debe seguir mostrando el rating de entonces. Sin SCD2 no hay reproducibilidad.
- **Bitemporalidad**: separa *valid time* (cuándo era cierto el hecho) de *transaction time* (cuándo lo supo el sistema). Es lo que permite responder a "¿cuál era la exposición al 31-dic **según lo que sabíamos el 5-ene**?" frente a "**según lo que sabemos hoy**". Los reprocesos y restatements dependen de esto.
- **Snapshot fact tables**: foto diaria completa en lugar de deltas. Más pesada pero infinitamente más fácil de auditar. En riesgo casi siempre gana.

## G.6 SQL avanzado — el repertorio que debes tener automatizado

### Funciones de ventana
```sql
SELECT
    business_date,
    counterparty_id,
    ead,
    LAG(ead)  OVER (PARTITION BY counterparty_id ORDER BY business_date) AS ead_prev,
    ead / NULLIF(LAG(ead) OVER (PARTITION BY counterparty_id ORDER BY business_date), 0) - 1 AS pct_chg,
    AVG(ead) OVER (PARTITION BY counterparty_id ORDER BY business_date
                   ROWS BETWEEN 19 PRECEDING AND CURRENT ROW)          AS ma_20d,
    STDDEV(ead) OVER (PARTITION BY counterparty_id ORDER BY business_date
                      ROWS BETWEEN 59 PRECEDING AND CURRENT ROW)       AS vol_60d,
    RANK()       OVER (PARTITION BY business_date ORDER BY ead DESC)   AS rk,
    SUM(ead)     OVER (PARTITION BY business_date ORDER BY ead DESC)
        / SUM(ead) OVER (PARTITION BY business_date)                   AS cum_share
FROM exposure_daily;
```
`cum_share` te da directamente la curva de concentración (Top-N) sin salir de SQL.

**Detalle que separa a un senior**: `ROWS BETWEEN` cuenta **filas físicas**; `RANGE BETWEEN` cuenta **valores lógicos** y agrupa los empates. Con fechas duplicadas dan resultados distintos.

### Deduplicación
```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY trade_id, business_date
                              ORDER BY load_timestamp DESC) AS rn
    FROM staging_trades
)
SELECT * FROM ranked WHERE rn = 1;
```

### Reconciliación entre sistemas (el patrón central del puesto)
```sql
SELECT
    COALESCE(a.trade_id, b.trade_id)                    AS trade_id,
    a.ead                                               AS ead_imm,
    b.ead                                               AS ead_capital,
    a.ead - b.ead                                       AS diff,
    CASE
        WHEN a.trade_id IS NULL                         THEN 'MISSING_IN_IMM'
        WHEN b.trade_id IS NULL                         THEN 'MISSING_IN_CAPITAL'
        WHEN ABS(a.ead - b.ead) <= 0.01                 THEN 'MATCH'
        WHEN ABS(a.ead - b.ead) / NULLIF(ABS(b.ead),0) < 0.001 THEN 'MATCH_TOLERANCE'
        ELSE 'BREAK'
    END                                                 AS status
FROM imm_output  a
FULL OUTER JOIN capital_engine b
    ON a.trade_id = b.trade_id AND a.business_date = b.business_date
WHERE COALESCE(a.business_date, b.business_date) = DATE '2026-07-24';
```
El **FULL OUTER JOIN** es la herramienta: captura simultáneamente diferencias de valor y de población. Un INNER JOIN esconde exactamente los breaks más graves (registros que faltan). Menciona esto en la entrevista.

### Gaps and islands (detectar días sin dato)
```sql
WITH d AS (
    SELECT counterparty_id, business_date,
           DATEDIFF(business_date,
                    LAG(business_date) OVER (PARTITION BY counterparty_id
                                             ORDER BY business_date)) AS gap
    FROM exposure_daily
)
SELECT * FROM d WHERE gap > 1;
```

### Otras piezas del repertorio
- **CTEs** y **CTEs recursivas** (jerarquías de grupos de contrapartidas — imprescindible para consolidar exposición a nivel de grupo económico).
- **GROUPING SETS / CUBE / ROLLUP**: subtotales multidimensionales en una sola pasada. Ideal para reporting jerárquico.
- **QUALIFY** (Snowflake, Teradata, Databricks): filtrar por función de ventana sin subconsulta.
- **EXCEPT / MINUS** e **INTERSECT** para comparar poblaciones.
- **Anti-join** con `NOT EXISTS` (preferible a `NOT IN`, que se rompe silenciosamente con NULLs).
- **PERCENTILE_CONT / APPROX_PERCENTILE**: cuantiles (para PFE empírica). `APPROX_PERCENTILE` (t-digest) es órdenes de magnitud más rápido a escala.
- **COUNT(DISTINCT x)** vs **APPROX_COUNT_DISTINCT** (HyperLogLog): la primera fuerza un shuffle enorme.
- **Semántica de NULL**: `NULL = NULL` es NULL, no TRUE. `COUNT(col)` ignora NULLs pero `COUNT(*)` no. Fuente inagotable de reconciliaciones erróneas.

### Rendimiento — reglas prácticas
1. Nunca `SELECT *` sobre formatos columnares (destruye la poda de columnas).
2. Filtra por partición lo antes posible (`WHERE business_date = ...`).
3. Broadcastea las dimensiones pequeñas.
4. Vigila el skew en `counterparty_id`.
5. Evita las UDFs de Python; usa funciones nativas o pandas UDF.
6. Lee siempre el plan de ejecución (`EXPLAIN`) antes de "optimizar" a ciegas.

## G.7 Calidad de datos y linaje — herramientas

| Categoría | Herramientas |
|---|---|
| Tests de calidad | **Great Expectations**, **Deequ / PyDeequ** (nativo Spark, de Amazon — muy adecuado a estos volúmenes), dbt tests, Soda |
| Linaje | OpenLineage/Marquez, Apache Atlas, **Solidatus** y **Collibra** (muy extendidas en banca europea para evidenciar BCBS 239) |
| Orquestación | Airflow, Dagster, Control-M (frecuente en banca) |
| Observabilidad | Monte Carlo, Anomalo, o dashboards propios sobre métricas de DQ |

Las **dimensiones de calidad de datos** que debes nombrar sin dudar: **exactitud, completitud, consistencia, puntualidad, validez, unicidad, integridad**. Son el vocabulario estándar en cualquier conversación de gobierno del dato.

---

# BLOQUE H — Plan de acción

## H.1 Ruta de 30 / 60 / 90 días

**Días 1-30 — dominio conceptual**
- Reproduce de memoria el diagrama EE → EffEE → EPE → EffEPE → EAD.
- Lee BCBS 279 (SA-CCR) y BCBS 239 completos. Son cortos y densos; los citarás en la entrevista.
- Lee los artículos 274-280f y 283-294 del CRR consolidado.
- Empieza *The xVA Challenge* de Jon Gregory (la referencia del sector). Capítulos de exposición, colateral y CVA.
- Repasa la Guía RDARR del BCE (2024).

**Días 31-60 — construir**
- Monta un mini-motor CCR en Python: cartera de 20 IRS, simulación Hull-White de un factor, valoración analítica, perfiles EE/EPE/EffEPE/PFE, gráficos.
- Implementa SA-CCR sobre la misma cartera y compara con el IMM. **Explicar la diferencia es una pregunta de entrevista casi segura.**
- Calcula CVA con una curva de hazard rates derivada de spreads de CDS.
- Añade colateral con threshold, MTA y MPOR, y mide el impacto.

**Días 61-90 — el eje datos, que es donde ganas el puesto**
- Añade una capa de calidad de datos: implementa las reglas de negocio de F.2.7 + Isolation Forest + MAD sobre los outputs.
- Escribe el script de reconciliación IMM ↔ SA-CCR con clasificación de breaks.
- Implementa la descomposición de ΔEAD (trades / mercado / colateral / residuo).
- Implementa Mann-Kendall + Theil-Sen + Pettitt sobre la serie de EAD del portfolio.
- Móntalo sobre PySpark, aunque sea en local, para poder decir con verdad que has trabajado el stack.

Este proyecto, en GitHub y bien documentado, vale **más que cualquier certificación** para este puesto concreto, porque demuestra exactamente los tres bullets de la oferta.

## H.2 Certificaciones: valoración honesta

| Cert. | Coste aprox. | Cobertura de CCR/CVA | Veredicto |
|---|---|---|---|
| **FRM (GARP)** | ~1.000-1.500 € total | **Parte II tiene módulos específicos de CCR, CVA, wrong-way risk y capital regulatorio** | **La mejor relación valor/coste para este puesto.** Reconocimiento alto en banca europea |
| **CQF** | ~20.000 £ | Muy quant: procesos estocásticos, pricing, ML | Sobredimensionado y caro para un rol de analítica de datos. Solo si tu objetivo a 5 años es modelización pura |
| **PRM (PRMIA)** | ~1.000 € | Similar al FRM, menos extendido | Reconocimiento notablemente inferior. No lo prioricé |

La oferta los marca como **desirable**, no essential. **No pospongas la candidatura** esperando a tener uno: apúntate al FRM Parte I mientras aplicas y mencionar que estás inscrito ya cubre la señal.

## H.3 Los huecos reales de tu perfil, sin edulcorar

1. **"3 años en risk analytics"** — tu experiencia es de análisis de inversión y BI, no de riesgos. No lo maquilles: reencuádralo con honestidad. Análisis multiactivo, valoración, VaR, automatización de pipelines financieros y construcción de reporting son **transferibles y demostrables**; el gap real es la exposición a un entorno de riesgo regulado con supervisor. Nómbralo tú antes de que lo hagan ellos, y compénsalo con el proyecto de H.1.

2. **Vocabulario operativo, no solo conceptual.** Puedes saber qué es EffEPE y aun así no saber cómo se ve un fichero de output IMM. Practica hablando de nombres de campo, granularidades, fechas de negocio y jerarquías de netting set, no solo de fórmulas.

3. **BCBS 239 es tu mayor oportunidad de diferenciación.** La mayoría de candidatos técnicos lo ignora o lo despacha en una frase. Es literalmente el bullet 2 de la oferta y el 3 depende de él. Un candidato que sepa hablar de linaje, golden source, CDEs y controles de reconciliación destaca de inmediato.

4. **Cuidado con la trampa de la IA.** Tu perfil incluye trabajo con agentes y LLMs. En una función de riesgo supervisada, mencionarlo mal suena a riesgo de gobernanza. Preséntalo como **automatización de controles y reporting con trazabilidad**, no como "modelos de IA para riesgo".

5. **Es un puesto de consultoría, 2 vacantes, remoto-Madrid.** Aclara desde el principio: entidad contratante real, duración del proyecto, tarifa/banda salarial, expectativa de presencia en Madrid, y qué significa exactamente la categoría "Senior Consultant" en su escala. Los detalles contractuales de un rol de consultoría en banca varían enormemente.

---

# Glosario rápido

| Sigla | Significado |
|---|---|
| **AAD** | Adjoint Algorithmic Differentiation |
| **BCBS** | Basel Committee on Banking Supervision |
| **CCP** | Central Counterparty (cámara de compensación) |
| **CCR** | Counterparty Credit Risk |
| **CDS** | Credit Default Swap |
| **COREP** | Common Reporting (reporting prudencial EBA) |
| **CRR / CRD** | Capital Requirements Regulation / Directive |
| **CSA** | Credit Support Annex |
| **CVA** | Credit Valuation Adjustment |
| **DVA** | Debit Valuation Adjustment |
| **EAD** | Exposure at Default |
| **EBA** | European Banking Authority |
| **EE / EPE** | Expected Exposure / Expected Positive Exposure |
| **EffEE / EffEPE** | Effective EE / Effective EPE |
| **EMIR** | European Market Infrastructure Regulation |
| **FRTB** | Fundamental Review of the Trading Book |
| **FVA / MVA / KVA** | Funding / Margin / Capital Valuation Adjustment |
| **GSIB** | Global Systemically Important Bank |
| **HHI** | Herfindahl-Hirschman Index |
| **IMM** | Internal Model Method |
| **IM / VM** | Initial Margin / Variation Margin |
| **ISDA** | International Swaps and Derivatives Association |
| **LGD** | Loss Given Default |
| **MPOR** | Margin Period of Risk |
| **MTA** | Minimum Transfer Amount |
| **NICA** | Net Independent Collateral Amount |
| **PD** | Probability of Default |
| **PFE** | Potential Future Exposure |
| **PIT** | Probability Integral Transform |
| **RC** | Replacement Cost |
| **RDARR** | Risk Data Aggregation and Risk Reporting |
| **RWA** | Risk Weighted Assets |
| **SA-CCR** | Standardised Approach for Counterparty Credit Risk |
| **SA-CVA / BA-CVA / AA-CVA** | Enfoques estandarizado / básico / alternativo de CVA |
| **SFT** | Securities Financing Transaction |
| **WWR** | Wrong-Way Risk |
| **XVA** | Familia de ajustes de valoración |

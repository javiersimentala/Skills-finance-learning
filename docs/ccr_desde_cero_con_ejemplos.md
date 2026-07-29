# CCR desde cero: métricas, siglas y regulación explicadas con ejemplos

*Documento pedagógico. No asume conocimiento previo. Todos los números están calculados a mano para que puedas reproducirlos.*

---

# PARTE 1 — La intuición: por qué el riesgo de contrapartida es distinto

## 1.1 El caso fácil: un préstamo

Tu banco presta 10 millones de euros a una empresa.

- ¿Cuánto puedes perder si la empresa quiebra? **10 millones** (menos lo recuperado).
- ¿Cuándo lo sabes? **El día que firmas.**
- ¿Cambia con el mercado? **No.**

La exposición es **conocida, determinista y unidireccional**. Solo tú tienes riesgo: la empresa no puede perder dinero porque tú quiebres.

## 1.2 El caso difícil: un derivado

Ahora tu banco firma un **swap de tipos de interés** con esa misma empresa.

> **¿Qué es un swap de tipos de interés (IRS)?**
> Un contrato en el que dos partes intercambian flujos de intereses sobre un nocional teórico. El nocional **no se intercambia**, solo sirve para calcular los pagos.
> Ejemplo: durante 5 años, tú pagas a la empresa un tipo variable (Euríbor 6M) sobre 100 millones, y ella te paga un tipo fijo del 3% sobre esos mismos 100 millones. Cada semestre se liquida solo la diferencia.
> La empresa lo hace para cubrirse: tiene deuda a tipo variable y quiere convertirla en fija.

Preguntas incómodas:

- ¿Cuánto puedes perder si la empresa quiebra? **Depende del día.**
- ¿Cuánto valdrá el contrato dentro de 3 años? **Nadie lo sabe.**
- ¿Puede la empresa perder dinero si quiebras tú? **Sí.**

### El mecanismo, con números

El día de la firma, el swap vale **cero** para ambas partes (se fija el tipo fijo precisamente para que así sea). Después, el mercado se mueve:

| Escenario | Qué pasa | Valor del swap para el banco | ¿Quién tiene riesgo? |
|---|---|---|---|
| Los tipos **bajan** al 1,5% | El banco cobra el 3% fijo, que ahora está por encima del mercado | **+4 M€** (a favor del banco) | El **banco** tiene riesgo sobre la empresa |
| Los tipos **suben** al 4,5% | El banco cobra un fijo por debajo del mercado | **−4 M€** (en contra del banco) | La **empresa** tiene riesgo sobre el banco |

**Aquí está toda la esencia del CCR:**

> Solo pierdes si la contrapartida quiebra **en un momento en que el contrato vale a tu favor**. Si quiebra cuando el contrato está en tu contra, no pierdes nada por el default (de hecho tienes una obligación que se extingue).

Matemáticamente:

```
Exposición(t) = max( Valor(t) , 0 )
```

Ese `max(·, 0)` es idéntico a la fórmula de pago de una **opción de compra**. Por eso el riesgo de contrapartida es, en el fondo, un problema de valoración de opciones: tienes una opción implícita sobre la solvencia de tu cliente que nunca quisiste comprar.

## 1.3 Las tres consecuencias

1. **La exposición futura hay que simularla**, no observarla. De ahí el Monte Carlo.
2. **Es un riesgo híbrido**: depende de factores de mercado (tipos, divisas) *y* de crédito (probabilidad de default). Ningún departamento lo posee en exclusiva, lo que genera trabajo de coordinación y de datos.
3. **Se mitiga con contratos**, no con capital: netting, colateral, cámaras de compensación.

---

# PARTE 2 — El diccionario: cada sigla, explicada

## 2.1 Las que definen el contrato

| Sigla | Nombre completo | Qué es, en una frase |
|---|---|---|
| **OTC** | Over The Counter | Derivado negociado bilateralmente, fuera de mercado organizado. Es donde vive el CCR |
| **IRS** | Interest Rate Swap | Intercambio de flujos fijo contra variable |
| **CDS** | Credit Default Swap | Seguro contra el impago de un emisor. Su precio (*spread*) es la fuente de la probabilidad de default de mercado |
| **SFT** | Securities Financing Transaction | Repos y préstamo de valores. También generan CCR |
| **ISDA** | International Swaps and Derivatives Association | La asociación que publica el contrato marco estándar (*ISDA Master Agreement*), que es lo que permite legalmente el netting |
| **CSA** | Credit Support Annex | El anexo del ISDA que regula el colateral: cuánto, cuándo, en qué |
| **CCP** | Central Counterparty | Cámara de compensación. Se interpone entre las dos partes y asume el riesgo, a cambio de márgenes |
| **Netting set** | (sin sigla) | Conjunto de operaciones con una contrapartida que se pueden compensar legalmente entre sí |

## 2.2 Las que definen el colateral

| Sigla | Nombre completo | Qué es |
|---|---|---|
| **VM** | Variation Margin | Colateral que sigue diariamente al valor de mercado. Reduce la exposición casi a cero |
| **IM** | Initial Margin | Colateral adicional que cubre el movimiento *futuro* durante la liquidación. No depende del MtM actual |
| **IA** | Independent Amount | El nombre "clásico" del IM en contratos bilaterales antiguos |
| **NICA** | Net Independent Collateral Amount | El IM neto (lo que recibes menos lo que entregas, ajustado por segregación) |
| **TH** | Threshold | Exposición que toleras **sin** pedir colateral. Un TH de 1 M€ significa: solo pido margen a partir del primer millón |
| **MTA** | Minimum Transfer Amount | Importe mínimo de una llamada de margen. Evita transferencias de 3.000 € |
| **MPOR** | Margin Period of Risk | Días entre la última llamada de margen honrada y el cierre de las posiciones tras el default. Típicamente **10 días hábiles** |
| **Haircut** | (sin sigla) | Descuento aplicado al colateral. Un bono con haircut del 4% valorado en 100 solo cubre 96 |
| **UMR** | Uncleared Margin Rules | Normativa que obliga a intercambiar IM y VM en derivados no compensados |

## 2.3 Las métricas de exposición — el núcleo

| Sigla | Nombre completo | Traducción práctica |
|---|---|---|
| **MtM** | Mark to Market | Valor de mercado hoy. Puede ser positivo o negativo |
| **EE** | Expected Exposure | La exposición **media** en una fecha futura concreta |
| **PFE** | Potential Future Exposure | La exposición en el **peor caso razonable** (percentil 95% o 99%) en esa fecha |
| **EPE** | Expected Positive Exposure | La media de las EE a lo largo del primer año |
| **EffEE** | Effective Expected Exposure | La EE "forzada" a no bajar nunca |
| **EffEPE** | Effective EPE | La media de las EffEE en el primer año. **Es la base del capital** |
| **EAD** | Exposure At Default | La exposición regulatoria final: `α × EffEPE` |
| **RC** | Replacement Cost | Lo que costaría hoy reemplazar el contrato si la contrapartida quebrara ahora mismo |

## 2.4 Las de crédito y capital

| Sigla | Nombre completo | Qué es |
|---|---|---|
| **PD** | Probability of Default | Probabilidad de que la contrapartida incumpla en un horizonte (normalmente 1 año) |
| **LGD** | Loss Given Default | Porcentaje que pierdes cuando incumple. `LGD = 1 − Tasa de recuperación` |
| **R** | Recovery rate | Lo que recuperas. Convención de mercado: 40% para corporates senior |
| **RWA** | Risk Weighted Assets | Activos ponderados por riesgo. La base sobre la que se calcula el capital |
| **CET1** | Common Equity Tier 1 | El capital de máxima calidad: acciones ordinarias y reservas |
| **IRB** | Internal Ratings Based | Enfoque de modelos internos para calcular la ponderación de riesgo de crédito |
| **SA** | Standardised Approach | Enfoque estándar, con ponderaciones fijadas por el regulador |

## 2.5 Los métodos de cálculo

| Sigla | Nombre completo | Qué es |
|---|---|---|
| **SA-CCR** | Standardised Approach for CCR | Fórmula cerrada prescrita por el regulador. Obligatoria como mínimo desde 2021 en la UE |
| **IMM** | Internal Model Method | Simulación Monte Carlo propia del banco. Requiere autorización del supervisor |
| **CEM** | Current Exposure Method | Método antiguo, ya derogado. Aparece en documentación heredada |

## 2.6 Los ajustes de valoración (familia XVA)

| Sigla | Nombre completo | Qué ajusta |
|---|---|---|
| **CVA** | Credit Valuation Adjustment | El coste de que **tu contrapartida** pueda quebrar |
| **DVA** | Debit Valuation Adjustment | El "beneficio" de que **tú** puedas quebrar. Contablemente existe; regulatoriamente se excluye |
| **FVA** | Funding Valuation Adjustment | El coste de financiar el colateral que entregas |
| **MVA** | Margin Valuation Adjustment | El coste de financiar el initial margin |
| **KVA** | Capital Valuation Adjustment | El coste del capital regulatorio durante la vida de la operación |
| **XVA** | (X = comodín) | El nombre colectivo de toda la familia |

---

# PARTE 3 — Las métricas paso a paso, con números reales

## 3.1 El montaje

**La operación:** Banco X firma un IRS a 5 años con Textil Ibérica S.A.
- Nocional: 100 M€
- El banco **recibe fijo** (3%) y **paga variable** (Euríbor 6M)
- Sin colateral (de momento)
- Valor hoy: 0 €

**El problema:** ¿cuánta exposición tenemos frente a Textil Ibérica dentro de 1, 2, 3, 4 y 5 años?

Nadie lo sabe. Así que lo **simulamos**.

## 3.2 Paso 1 — Generar escenarios

Un motor real simula 5.000 o 10.000 trayectorias de los tipos de interés. Aquí usamos **10**, para que puedas seguir la aritmética a mano.

En cada escenario y cada fecha, revaluamos el swap. Estos son los valores de mercado resultantes (millones de €; negativo = a favor del cliente):

| Escenario | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|
| 1 | +3,0 | +4,5 | +3,5 | +2,0 | 0 |
| 2 | +1,5 | +2,0 | +1,5 | +0,8 | 0 |
| 3 | −2,0 | −3,0 | −2,5 | −1,5 | 0 |
| 4 | +4,5 | +6,0 | +5,0 | +2,8 | 0 |
| 5 | −1,0 | −2,5 | −2,0 | −1,0 | 0 |
| 6 | +0,5 | +1,0 | +0,5 | +0,2 | 0 |
| 7 | −3,5 | −5,0 | −4,0 | −2,2 | 0 |
| 8 | +2,0 | +3,0 | +2,5 | +1,4 | 0 |
| 9 | −0,5 | +0,5 | +0,5 | +0,3 | 0 |
| 10 | +6,0 | +8,0 | +6,5 | +3,5 | 0 |

*Nota: en el año 5 el swap vence y su valor es cero por construcción.*

## 3.3 Paso 2 — Convertir valor en exposición

Aplicamos `max(V, 0)` celda a celda. **Los números negativos se convierten en cero**: si el cliente quiebra cuando le debemos dinero a él, no perdemos nada.

| Escenario | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|
| 1 | 3,0 | 4,5 | 3,5 | 2,0 | 0 |
| 2 | 1,5 | 2,0 | 1,5 | 0,8 | 0 |
| 3 | **0** | **0** | **0** | **0** | 0 |
| 4 | 4,5 | 6,0 | 5,0 | 2,8 | 0 |
| 5 | **0** | **0** | **0** | **0** | 0 |
| 6 | 0,5 | 1,0 | 0,5 | 0,2 | 0 |
| 7 | **0** | **0** | **0** | **0** | 0 |
| 8 | 2,0 | 3,0 | 2,5 | 1,4 | 0 |
| 9 | **0** | 0,5 | 0,5 | 0,3 | 0 |
| 10 | 6,0 | 8,0 | 6,5 | 3,5 | 0 |

> **Observa la asimetría.** La distribución de exposición ya no se parece a la de valores: tiene un montón de ceros apilados y una cola larga a la derecha. Esta es la razón de fondo por la que en CCR no puedes usar la media y la desviación típica ingenuamente, ni suponer normalidad. Recuérdalo cuando llegues a la parte de estadística.

## 3.4 Paso 3 — EE (Expected Exposure)

**Definición:** la media de la exposición en cada fecha, a través de todos los escenarios.

**Año 1:**
```
(3,0 + 1,5 + 0 + 4,5 + 0 + 0,5 + 0 + 2,0 + 0 + 6,0) / 10 = 17,5 / 10 = 1,75 M€
```

Repitiendo para cada año:

| | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|
| **EE** | **1,75** | **2,50** | **1,95** | **1,10** | **0** |

### Por qué el perfil tiene forma de joroba

Es el patrón clásico de un swap y debes poder explicarlo sin dudar. Compiten dos fuerzas:

- **Efecto difusión** (empuja hacia arriba): cuanto más lejos miras, más se han podido mover los tipos, así que la horquilla de valores posibles se ensancha.
- **Efecto amortización** (empuja hacia abajo): cada flujo pagado es un flujo menos que queda en el contrato. Al vencimiento no queda nada, y el valor es forzosamente cero.

Al principio manda la difusión; al final manda la amortización. El pico suele estar entre 1/3 y 1/2 de la vida del contrato. **Aquí, en el año 2.**

Corolario práctico: un producto con pago único al vencimiento (un forward FX, un bono estructurado) tiene el perfil creciente hasta el final, no en joroba. Si ves un forward con perfil de joroba en un fichero de producción, hay un error.

## 3.5 Paso 4 — PFE (Potential Future Exposure)

**Definición:** en lugar de la media, el **percentil alto** de la distribución. Normalmente 95% o 99%.

Con solo 10 escenarios usaremos el percentil 90% ≈ el 9º valor de la lista ordenada.

**Año 2**, exposiciones ordenadas de menor a mayor:
```
0 · 0 · 0 · 0,5 · 1,0 · 2,0 · 3,0 · 4,5 · 6,0 · 8,0
                                        ↑
                                    9º valor = 6,0
```

| | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|
| **EE** | 1,75 | 2,50 | 1,95 | 1,10 | 0 |
| **PFE 90%** | **4,50** | **6,00** | **5,00** | **2,80** | **0** |

**Peak PFE** = el máximo de todo el perfil = **6,00 M€ en el año 2**.

### Para qué sirve cada una — la distinción crítica

| | EE | PFE |
|---|---|---|
| Responde a | "¿Cuánto espero perder de media?" | "¿Cuánto podría perder en un mal día?" |
| Se usa para | **Capital y CVA** | **Límites de crédito** |
| Quién la mira | Riesgo regulatorio, finanzas | El comité de crédito, el gestor de la relación |

Cuando un comité aprueba una línea de "50 millones para Textil Ibérica", está aprobando un límite contra el **PFE**, no contra la EE. Un operador que quiera cerrar un swap nuevo consumirá línea según cuánto suba el PFE del netting set. Confundir estos dos usos es un error conceptual grave.

## 3.6 Paso 5 — EffEE (Effective Expected Exposure)

**Definición:** la EE, pero obligada a no bajar nunca.

```
EffEE(t) = max( EffEE(t−1), EE(t) )
```

Partimos de la exposición actual (0, porque el swap vale cero hoy):

| | Hoy | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---|---|---|---|---|---|
| EE | 0 | 1,75 | 2,50 | 1,95 | 1,10 | 0 |
| **EffEE** | 0 | **1,75** | **2,50** | **2,50** | **2,50** | **2,50** |

A partir del año 2, EffEE se queda **congelada en el máximo alcanzado**.

### ¿Por qué esta regla tan rara?

Imagina que en lugar de un swap a 5 años tienes con el cliente un **FRA a 3 meses que renuevas cada trimestre**. La EE sube durante el trimestre y vuelve a cero al vencer. Un cálculo ingenuo diría: "la exposición media es baja, no hace falta mucho capital".

Pero eso es falso: **vas a renovar la operación**. El riesgo no desaparece, se recicla. Es el llamado **rollover risk**.

Al forzar la monotonía, el regulador impide que las operaciones cortas renovables subestimen el capital. Es una regla deliberadamente conservadora, y es exactamente la clase de detalle que se pregunta en una entrevista para ver si entiendes o solo memorizas.

## 3.7 Paso 6 — EPE y EffEPE

**Definición regulatoria (importante y frecuentemente mal recordada):** EPE y EffEPE son medias **ponderadas por tiempo** calculadas sobre el **primer año** de vida del contrato (o hasta el vencimiento, si es menor de un año).

Nuestra rejilla anual es demasiado gruesa para eso, así que hagamos zoom en el primer año con rejilla trimestral. Supón que la simulación devuelve:

| Fecha | Δt | EE | EffEE |
|---|---|---|---|
| 0,25 años | 0,25 | 1,20 | 1,20 |
| 0,50 años | 0,25 | 1,80 | 1,80 |
| 0,75 años | 0,25 | 1,60 | **1,80** ← se congela |
| 1,00 años | 0,25 | 1,75 | **1,80** ← sigue congelada |

**EPE:**
```
EPE = (1,20 + 1,80 + 1,60 + 1,75) × 0,25 = 6,35 × 0,25 = 1,5875 M€
```

**EffEPE:**
```
EffEPE = (1,20 + 1,80 + 1,80 + 1,80) × 0,25 = 6,60 × 0,25 = 1,65 M€
```

Comprueba la desigualdad: **EffEPE (1,65) ≥ EPE (1,59)**. Siempre. Si en un fichero de producción encuentras lo contrario, es un bug.

## 3.8 Paso 7 — EAD y el factor alpha

```
EAD = α × EffEPE = 1,4 × 1,65 = 2,31 M€
```

### ¿Qué es alpha y de dónde sale el 1,4?

α = 1,4 es un **multiplicador de seguridad** fijado por el regulador. Puedes usar tu propia estimación con aprobación supervisora, pero nunca por debajo de **1,2**.

Cubre lo que un cálculo de EffEPE "limpio" no captura:

1. **Correlación entre contrapartidas** — el modelo calcula cada netting set por separado, pero en una crisis todas las exposiciones suben a la vez.
2. **Wrong-way risk general** — la exposición tiende a ser alta precisamente cuando la contrapartida está peor.
3. **Concentración** — si tienes 3 clientes en lugar de 3.000, la diversificación implícita no existe.
4. **Error de estimación** del propio modelo.

Conceptualmente, α es el cociente entre el capital económico que necesitarías con exposición estocástica y el que necesitarías si la exposición fuera fija e igual a EPE. El valor 1,4 salió de estudios del sector durante Basilea II sobre carteras representativas.

## 3.9 Resumen visual de la cadena

```
10.000 escenarios de tipos de interés
        ↓  (revaluación del swap en cada escenario y fecha)
Matriz de valores  V(escenario, fecha)
        ↓  max(V, 0)
Matriz de exposiciones
        ↓  media por columna              ↓ percentil 95% por columna
      EE(t)                              PFE(t)  →  LÍMITES DE CRÉDITO
        ↓  máximo acumulado
    EffEE(t)
        ↓  media ponderada por tiempo, primer año
     EffEPE = 1,65 M€
        ↓  × α (1,4)
       EAD = 2,31 M€  →  CAPITAL REGULATORIO
```

---

# PARTE 4 — Colateral: cómo cambia todo

## 4.1 El montaje

Ahora Textil Ibérica firma un CSA con estos términos:

- **Threshold**: 1,0 M€
- **MTA**: 0,25 M€
- **Frecuencia**: diaria
- **Colateral**: efectivo en euros
- **MPOR**: 10 días hábiles

## 4.2 Cómo funciona, día a día

| Día | Valor del swap | Colateral que deberíamos tener | ¿Se pide margen? |
|---|---|---|---|
| 1 | +0,6 M€ | 0 (está por debajo del TH de 1,0) | No |
| 2 | +1,1 M€ | 0,1 M€ (exceso sobre TH) | **No**: 0,1 < MTA de 0,25 |
| 3 | +1,4 M€ | 0,4 M€ | **Sí**: se pide 0,4 M€ |
| 4 | +2,0 M€ | 1,0 M€ | Sí: se pide 0,6 M€ más |
| 5 | +1,2 M€ | 0,2 M€ | Devolución… pero 0,8 > MTA, sí se devuelve |

**Exposición residual = Valor − Colateral**, que oscila alrededor del threshold pero nunca se cancela del todo.

## 4.3 El MPOR: por qué el colateral no elimina el riesgo

Escenario de default, paso a paso:

```
Día 0   El cliente honra su última llamada de margen. Estamos cubiertos.
Día 1   El cliente no paga. ¿Retraso operativo o problema real?
Día 3   Se declara el evento de incumplimiento formal.
Día 5   Se notifica la terminación anticipada del ISDA.
Día 8   Se valoran las posiciones y se calcula el importe de cierre.
Día 10  Se reemplazan las coberturas en el mercado.
```

Durante esos **10 días el mercado sigue moviéndose y tú no recibes más colateral**. Si los tipos se mueven en tu contra, la pérdida es real.

**Ejemplo numérico:**
- Exposición cubierta el día 0: 0 (perfectamente colateralizada)
- Movimiento adverso del mercado en 10 días: 1,8 M€
- Threshold no cubierto: 1,0 M€
- MTA pendiente: 0,25 M€
- **Pérdida potencial ≈ 3,05 M€**

Compara con la exposición **sin** CSA, cuyo pico era 6,0 M€. El colateral no ha eliminado el riesgo: lo ha reducido a la mitad y ha cambiado su naturaleza (de riesgo de mercado a largo plazo a riesgo de mercado en una ventana de 10 días).

## 4.4 Reglas del MPOR que debes saber

| Situación | MPOR |
|---|---|
| Netting set con margen, estándar | **10 días hábiles** |
| Netting set con **más de 5.000 operaciones** | **20 días hábiles** |
| Colateral ilíquido o derivados difíciles de reemplazar | **20 días hábiles** |
| Más de 2 disputas de margen que excedieron el MPOR en los 2 últimos trimestres | **Se duplica** |
| Repos y operaciones compensadas en CCP | **5 días** |

> **Dato de campo**: el MPOR es uno de los campos que más *breaks* de datos genera en producción, porque depende de atributos que viven en el sistema de colateral (número de trades, tipo de colateral, historial de disputas) y no en el sistema de trades. Reconciliar el MPOR aplicado contra los atributos reales del CSA es una tarea clásica de integridad de datos.

---

# PARTE 5 — SA-CCR con ejemplo numérico

## 5.1 Qué es y por qué existe

El **SA-CCR** es la alternativa al IMM para quien no tiene modelo aprobado. Es una fórmula cerrada: metes los datos del contrato y sale una EAD, sin simular nada.

En la UE es obligatorio desde **junio de 2021** (CRR2). Aunque tu banco use IMM, el SA-CCR se sigue calculando siempre porque alimenta el ratio de apalancamiento, las grandes exposiciones y el *output floor*.

## 5.2 La fórmula

```
EAD = 1,4 × ( RC + PFE )
```

## 5.3 Ejemplo trabajado

Mismo swap: nocional 100 M€, 5 años restantes, **sin colateral**, valor actual **+2,0 M€**.

### Paso 1 — Replacement Cost
```
RC = max(V − C, 0) = max(2,0 − 0, 0) = 2,0 M€
```

### Paso 2 — Nocional ajustado
Para tipos de interés, el nocional se ajusta por una **duración supervisora**:
```
SD = [ exp(−0,05 × S) − exp(−0,05 × E) ] / 0,05
```
donde S = inicio (0 años) y E = fin (5 años).
```
SD = (1 − exp(−0,25)) / 0,05 = (1 − 0,7788) / 0,05 = 0,2212 / 0,05 = 4,424

Nocional ajustado = 100 × 4,424 = 442,4 M€
```
La lógica: un swap a 5 años es mucho más sensible a los tipos que uno a 1 año. La duración lo escala.

### Paso 3 — Add-on
```
Delta supervisora = +1  (posición lineal, larga)
Maturity factor   = 1   (sin margen y vencimiento ≥ 1 año)
Supervisory factor (tipos de interés) = 0,5%

AddOn = 0,5% × 442,4 × 1 × 1 = 2,212 M€
```

### Paso 4 — Multiplicador
```
mult = min{ 1 ; 0,05 + 0,95 × exp[ (V − C) / (2 × 0,95 × AddOn) ] }
```
Como `V − C = +2,0` es positivo, la exponencial es mayor que 1, y el mínimo devuelve **1**.

El multiplicador solo baja de 1 cuando estás **sobrecolateralizado** (V − C negativo), y tiene un suelo del 5%: nunca llega a cero, porque el regulador no acepta que ningún derivado tenga riesgo nulo.

### Paso 5 — Resultado
```
PFE = 1 × 2,212 = 2,212 M€
EAD = 1,4 × (2,0 + 2,212) = 1,4 × 4,212 = 5,90 M€
```

## 5.4 La comparación que importa

| Método | EAD |
|---|---|
| IMM (Parte 3) | 2,31 M€ |
| SA-CCR | 5,90 M€ |

*(Los supuestos de ambos ejemplos no son idénticos, así que la comparación es direccional, no exacta.)*

**El SA-CCR es sistemáticamente más conservador.** Ahí está el incentivo económico del IMM: menos capital inmovilizado. Y también la razón de que el supervisor lo escrute tanto — un modelo interno es, por construcción, un modelo que reduce tu propio requerimiento de capital.

El **output floor** de CRR3 existe precisamente para poner un tope a ese ahorro: los RWA calculados con modelos internos no pueden bajar de un porcentaje de los calculados con métodos estándar. Se escalona desde el 50% en 2025 hasta el **72,5% en 2030**.

---

# PARTE 6 — CVA con ejemplo numérico

## 6.1 La idea

Hasta ahora hemos hablado de **capital**: cuánto colchón necesitas por si acaso. El **CVA** es otra cosa: es **precio**.

> Un swap con el Tesoro alemán y un swap idéntico con una pyme **no valen lo mismo**, porque la probabilidad de cobrar es distinta. El CVA es exactamente esa diferencia de valor.

```
Valor real = Valor sin riesgo de crédito − CVA
```

Y es dinero contante: el CVA se contabiliza en la cuenta de resultados y se recalcula cada día. Si el spread de crédito de tu cliente se dispara, tienes una **pérdida contable inmediata** aunque nadie haya incumplido nada.

## 6.2 La fórmula

```
CVA = LGD × Σᵢ  EE*(tᵢ) × PD(tᵢ₋₁, tᵢ)
```

En palabras: **por cada tramo de tiempo, multiplica lo que esperas tener expuesto por la probabilidad de que incumplan justo en ese tramo, y por lo que perderías si incumplen. Suma todo.**

`EE*` lleva asterisco porque es la EE **descontada** y calculada en medida **riesgo-neutral** (ver 6.5).

## 6.3 Ejemplo trabajado

**Datos:**
- Perfil de EE: el de la Parte 3
- El CDS a 5 años de Textil Ibérica cotiza a **200 puntos básicos** (2%)
- Tasa de recuperación **R = 40%** → **LGD = 60%**
- Tipo de descuento: 3%

### Paso 1 — Del spread a la probabilidad de default

Aproximación estándar de mercado (*credit triangle*):
```
λ ≈ spread / (1 − R) = 0,02 / 0,60 = 0,0333
```
λ es la **tasa de hazard**: la intensidad instantánea de default. La probabilidad de supervivencia es:
```
S(t) = exp(−λ × t)
```

| t | S(t) | PD en el intervalo |
|---|---|---|
| 1 | 0,9672 | 1 − 0,9672 = **0,0328** |
| 2 | 0,9355 | 0,9672 − 0,9355 = **0,0317** |
| 3 | 0,9048 | 0,9355 − 0,9048 = **0,0307** |
| 4 | 0,8752 | 0,9048 − 0,8752 = **0,0296** |
| 5 | 0,8465 | 0,8752 − 0,8465 = **0,0287** |

Fíjate: la probabilidad de incumplir **en cada año concreto** baja ligeramente, porque para incumplir en el año 4 primero hay que haber sobrevivido tres años.

### Paso 2 — EE descontada en el punto medio de cada intervalo

| Intervalo | EE media | Factor descuento | EE* |
|---|---|---|---|
| 0–1 | (0 + 1,75)/2 = 0,875 | 0,985 | 0,862 |
| 1–2 | (1,75 + 2,50)/2 = 2,125 | 0,956 | 2,031 |
| 2–3 | (2,50 + 1,95)/2 = 2,225 | 0,928 | 2,065 |
| 3–4 | (1,95 + 1,10)/2 = 1,525 | 0,900 | 1,373 |
| 4–5 | (1,10 + 0)/2 = 0,550 | 0,874 | 0,481 |

### Paso 3 — Sumar

| Intervalo | EE* | PD | Producto |
|---|---|---|---|
| 0–1 | 0,862 | 0,0328 | 0,02827 |
| 1–2 | 2,031 | 0,0317 | 0,06438 |
| 2–3 | 2,065 | 0,0307 | 0,06340 |
| 3–4 | 1,373 | 0,0296 | 0,04064 |
| 4–5 | 0,481 | 0,0287 | 0,01380 |
| | | **Suma** | **0,21049** |

```
CVA = 0,60 × 0,21049 = 0,1263 M€ ≈ 126.000 €
```

## 6.4 Qué significa ese número

Sobre un nocional de 100 M€, el CVA es **126.000 €**, es decir **12,6 puntos básicos del nocional**.

Traducción operativa: si el operador cotizó el swap "a mercado" sin cargar el CVA, el banco reconoce **126.000 € de pérdida el día 1**. Por eso existen los **desks de XVA**: cobran ese cargo al cliente y gestionan (cubren) la exposición resultante.

Y por eso el CVA es un tema políticamente delicado en cualquier banco: el desk de XVA le está cobrando dinero al desk comercial, y ese cobro depende de un número que produce el equipo de riesgos. Que ese número sea trazable y reconciliable no es un capricho de auditoría, es una condición para que la organización funcione.

## 6.5 La distinción que separa a quien entiende de quien recita

| | EAD (capital) | CVA (contable) |
|---|---|---|
| Medida de probabilidad | **Real / histórica** | **Riesgo-neutral** |
| Origen de la PD | Modelos internos IRB | Implícita en los **spreads de CDS** |
| Calibración | Datos históricos, 3 años + periodo de estrés | Datos de mercado del día |
| ¿Se descuenta? | No de la misma forma | **Sí** |
| Métrica base | EffEPE | EE descontada |
| Para qué | Requerimiento de capital | Precio y P&L |

Confundir estas dos medidas es el error conceptual más común entre candidatos que han estudiado el tema por su cuenta. **Si solo te llevas una cosa de esta parte, que sea esta tabla.**

## 6.6 Wrong-Way Risk

La fórmula del CVA asume que exposición y default son **independientes**. Casi nunca lo son.

**Wrong-way risk (riesgo de correlación adversa):** la exposición crece justo cuando la contrapartida empeora.

- **General**: vendes cobertura de tipo de cambio a un banco turco. Si la lira se hunde, tu exposición contra él sube… y su solvencia cae. La misma causa mueve ambas cosas.
- **Específico**: recibes como colateral acciones de la propia contrapartida. Si quiebra, el colateral vale cero exactamente cuando lo necesitas. Es tan grave que el tratamiento regulatorio lo penaliza explícitamente.

**Right-way risk** es lo contrario y es mucho menos frecuente de lo que se declara. Buena parte del "right-way" que aparece en los informes es wrong-way mal analizado.

El regulador exige **identificarlo, monitorizarlo y reportarlo trimestralmente**. En la práctica esto se traduce en cruzar exposiciones por factor de riesgo contra el sector, el país y el emisor de la contrapartida y del colateral — es decir, en un problema de datos, no de matemáticas.

---

# PARTE 7 — De la EAD al capital: la cadena completa

Muchos se quedan en la EAD sin saber qué pasa después. Esto es lo que pasa.

```
EAD = 2,31 M€
   ↓  × ponderación de riesgo (según rating y método)
RWA = 2,31 × 100% = 2,31 M€
   ↓  × 8% (requerimiento mínimo de Pilar 1)
Capital mínimo = 184.800 €
   ↓  + buffers (conservación 2,5%, anticíclico, G-SII, Pilar 2)
Capital efectivo ≈ 300.000 – 350.000 €
```

**Interpretación de negocio:** para hacer este swap, el banco tiene que inmovilizar en torno a **300.000 € de fondos propios** durante 5 años. Si los accionistas exigen un 12% de rentabilidad, el swap debe generar unos **36.000 € al año** solo para cubrir el coste del capital.

De ahí sale el **KVA** y de ahí sale que un operador te pregunte con verdadera urgencia si el trade "consume mucho capital". Ahora sabes de dónde sale ese número, y por qué la calidad del dato que lo alimenta importa.

---

# PARTE 8 — Quién hace las reglas

## 8.1 La cadena, de arriba abajo

```
┌──────────────────────────────────────────────────────────┐
│ BCBS — Comité de Supervisión Bancaria de Basilea         │
│ Foro internacional. Publica ESTÁNDARES.                  │
│ ⚠️ NO son ley. Nadie está obligado por ellos             │
└──────────────────────────────────────────────────────────┘
                          ↓ transposición
┌──────────────────────────────────────────────────────────┐
│ UNIÓN EUROPEA                                            │
│ • CRR (Reglamento) → aplicación DIRECTA en todos los     │
│   Estados miembros, sin necesidad de ley nacional        │
│ • CRD (Directiva) → requiere transposición nacional      │
└──────────────────────────────────────────────────────────┘
                          ↓ desarrollo técnico
┌──────────────────────────────────────────────────────────┐
│ EBA — Autoridad Bancaria Europea                         │
│ RTS, ITS, Guidelines, plantillas COREP/FINREP            │
└──────────────────────────────────────────────────────────┘
                          ↓ supervisión
┌──────────────────────────────────────────────────────────┐
│ BCE (MUS) → entidades significativas (Santander lo es)   │
│ Banco de España → entidades menos significativas         │
└──────────────────────────────────────────────────────────┘
```

**La distinción Reglamento/Directiva importa y se pregunta**: el CRR se aplica tal cual en España, sin pasar por las Cortes. La CRD necesita transposición, y ahí es donde aparecen las divergencias entre países.

## 8.2 Los tres Pilares de Basilea

| Pilar | Contenido | Ejemplo en CCR |
|---|---|---|
| **Pilar 1** | Requerimientos mínimos de capital, calculados con fórmula | EAD por SA-CCR o IMM → RWA → 8% |
| **Pilar 2** | Revisión supervisora. El banco hace su **ICAAP**; el supervisor su **SREP** y puede exigir capital adicional (**P2R**, **P2G**) | Si tu modelo IMM tiene debilidades, el BCE te añade un recargo |
| **Pilar 3** | Divulgación pública al mercado | Plantillas **CCR1 a CCR8** en el informe con relevancia prudencial |

## 8.3 Cronología

| Año | Hito | Qué trajo al CCR |
|---|---|---|
| 1988 | Basilea I | Primer marco de capital. Muy tosco |
| 2004 | Basilea II | Introduce **IMM** y los modelos internos |
| 2008 | Crisis financiera | Se descubre que dos tercios de las pérdidas de CCR fueron **por deterioro de CVA**, no por defaults reales |
| 2010–17 | Basilea III | Añade el cargo de capital por **CVA**, endurece el CCR, crea **SA-CCR** |
| 2013 | **BCBS 239** | Principios de agregación de datos de riesgo |
| 2019 | CRR2 en la UE | **SA-CCR aplicable desde junio de 2021** |
| 2024 | Publicación de **CRR3** | Reglamento (UE) 2024/1623 |
| **2025** | **CRR3 aplicable (1 de enero)** | Nuevos enfoques de **CVA**, *output floor* |
| **2027** | FRTB (riesgo de mercado) | Aplazado dos veces por motivos de nivel competitivo internacional |

---

# PARTE 9 — CRR: lo que necesitas saber

## 9.1 Identificación

- **CRR**: Reglamento (UE) 575/2013, *Capital Requirements Regulation*.
- **CRR2**: Reglamento (UE) 2019/876.
- **CRR3**: Reglamento (UE) 2024/1623, **aplicable desde el 1 de enero de 2025**.

Es un texto **consolidado**: CRR2 y CRR3 no son documentos separados, son modificaciones del CRR original. Cuando alguien dice "el artículo 274 del CRR", se refiere al texto vigente hoy.

## 9.2 Dónde vive el CCR dentro del CRR

| Artículos | Contenido |
|---|---|
| **271–273** | Definiciones y métodos permitidos |
| **274–280f** | **SA-CCR**: RC, add-ons por clase de activo, hedging sets, deltas supervisoras |
| **281–282** | Método simplificado y método de exposición original |
| **283–294** | **IMM**: autorización, requisitos de modelo, calibración de estrés, backtesting, validación |
| **291** | **Wrong-way risk** |
| **300–311** | Exposiciones frente a **CCPs** |
| **Título VI** | Riesgo de **CVA** |
| **Parte Cuarta** | **Grandes exposiciones** (usa EAD de SA-CCR) |
| **Art. 465** | **Output floor** y su calendario |

## 9.3 Lo que CRR3 cambió y debes tener fresco

**1. Output floor (art. 465).** Los RWA por modelos internos no pueden bajar de un porcentaje de los RWA estándar:

| 2025 | 2026 | 2027 | 2028 | 2029 | 2030+ |
|---|---|---|---|---|---|
| 50% | 55% | 60% | 65% | 70% | **72,5%** |

**Consecuencia operativa directa:** hay que calcular **siempre las dos cosas**, IMM y estándar, y reconciliarlas. Cualquier equipo de datos de CCR vive con esta doble contabilidad.

**2. Nuevos enfoques de CVA (desde el 1-ene-2025).** Se elimina el enfoque avanzado basado en modelo interno. Quedan tres:

| Enfoque | Para quién | Cómo funciona |
|---|---|---|
| **AA-CVA** (alternativo) | Bancos con nocional de derivados no compensados por debajo de 100.000 M€ | Capital = 100% del requerimiento por CCR |
| **BA-CVA** (básico) | Por defecto | Fórmula cerrada. Versión reducida (sin coberturas) o completa (con coberturas elegibles) |
| **SA-CVA** (estandarizado) | Requiere **aprobación supervisora** | Basado en **sensibilidades** (delta y vega), diseño alineado con FRTB |

**3. Exenciones de CVA en la UE.** La UE mantiene exenciones que Basilea no contempla (contrapartidas no financieras, fondos de pensiones, soberanos, intragrupo). Es una divergencia conocida y criticada. CRR3 añade la **obligación de reportar** las operaciones exentas.

**4. FRTB aplazado al 1 de enero de 2027**, aunque el **reporting** de FRTB aplica desde 2025. Distinguir "reporting" de "requerimiento de capital" es un matiz que demuestra que estás al día.

## 9.4 Reporting: dónde acaban todos estos números

- **COREP** (Common Reporting): el paquete de plantillas prudenciales de la EBA. Las de CCR están en la **serie C 34.xx** — exposiciones por método, SA-CCR, top 20 contrapartidas, composición del colateral, exposiciones a CCPs, flujos de RWA. *(Verifica siempre los números concretos contra el ITS vigente: cambian con cada revisión.)*
- **Pilar 3**: plantillas públicas **CCR1 a CCR8**.
- **FINREP**: reporting financiero, donde vive el CVA contable.

**Punto crítico y muy poco apreciado:** COREP, Pilar 3, FINREP y el reporting interno de gestión **deben cuadrar entre sí**. Cuando no cuadran, alguien tiene que explicar por qué, con evidencia. Ese "alguien" es, con altísima probabilidad, el equipo del puesto al que estás optando. La reconciliación entre marcos de reporte es el trabajo, no un accesorio del trabajo.

---

# PARTE 10 — BCBS 239: la norma que define este puesto

## 10.1 La historia que explica por qué existe

Septiembre de 2008. Lehman Brothers quiebra. Los reguladores llaman a los grandes bancos con una pregunta que parece trivial:

> *"¿Cuál es su exposición total al grupo Lehman?"*

**Muchos bancos tardaron días o semanas en responder.** No porque no tuvieran los datos, sino porque estaban repartidos entre docenas de sistemas, en distintos países, con distintos identificadores de cliente, distintas convenciones y sin forma automática de agregarlos. En algunos casos hubo que enviar hojas de cálculo por correo electrónico entre filiales.

La lección fue brutal: **de nada sirve un modelo de riesgo excelente si no puedes agregar los datos a tiempo.** Un banco que no sabe cuánto debe, no puede gestionar el riesgo por sofisticado que sea su Monte Carlo.

En enero de 2013 el Comité de Basilea publicó **BCBS 239 — *Principles for effective risk data aggregation and risk reporting***. Obligatorio para los bancos sistémicos globales (**G-SIB**) desde 2016. **Santander es G-SIB**, así que le aplica en su totalidad.

## 10.2 Los 14 principios

### Bloque I — Gobernanza e infraestructura

**1. Gobernanza.** El consejo de administración es responsable. Debe haber roles definidos, propietarios del dato identificados y validación independiente.

**2. Arquitectura de datos e infraestructura IT.** Diseñada específicamente para soportar la agregación de riesgos, **también en situaciones de crisis** — es decir, cuando más falta hace y más frágil suele ser.

### Bloque II — Capacidades de agregación

**3. Exactitud e integridad.** Los datos deben ser precisos y fiables. La agregación debe estar **automatizada** para minimizar el error humano. Debe conciliarse con otras fuentes, incluida la contabilidad.

**4. Completitud.** Capturar **todos** los datos materiales de riesgo del grupo: todas las líneas de negocio, entidades legales, tipos de activo, regiones.

**5. Puntualidad.** Generar los datos agregados **a tiempo**, con capacidad de acelerar el cierre en situaciones de estrés.

**6. Adaptabilidad.** Poder responder a peticiones *ad hoc* sin reconstruir el sistema. La prueba de fuego: *"dame la exposición al sector inmobiliario turco a fecha de ayer"* debe resolverse en horas, no en semanas.

### Bloque III — Reporting

**7. Exactitud** del informe, conciliada con los datos fuente.
**8. Comprehensividad**: cubrir todas las áreas materiales de riesgo.
**9. Claridad y utilidad**: el informe debe servir para **decidir**, no para archivar.
**10. Frecuencia** adecuada al riesgo, aumentable en estrés.
**11. Distribución** a las personas correctas, con confidencialidad.

### Bloque IV — Supervisión

**12. Revisión** supervisora periódica. **13. Medidas correctoras** y facultades supervisoras. **14. Cooperación** entre supervisores de origen y de acogida.

## 10.3 Qué significa esto en tu día a día

Los principios suenan abstractos. Aquí está su traducción operativa:

| Principio | Lo que realmente tienes que construir |
|---|---|
| **Exactitud (3)** | Controles automáticos de calidad con umbrales definidos. Reconciliación front office ↔ riesgos ↔ finanzas. Registro de **todo** ajuste manual con autor, motivo y aprobador |
| **Completitud (4)** | Controles de cobertura: número de trades y nocional en el motor frente al sistema fuente. Identificación explícita de lo excluido y de su materialidad |
| **Puntualidad (5)** | SLA de disponibilidad del dato. Monitorización de tiempos de proceso. Plan de cierre acelerado |
| **Adaptabilidad (6)** | Modelo de datos que permita cortar por cualquier dimensión sin desarrollo previo |
| **Todos** | **Linaje de datos**: poder recorrer cualquier número del informe hacia atrás hasta el trade y el dato de mercado que lo originaron |

## 10.4 Vocabulario de gobierno del dato que debes manejar

| Término | Significado |
|---|---|
| **Golden source** | El sistema declarado como fuente única de verdad para un dato concreto. Si hay dos, hay un problema |
| **Data owner / steward** | Quien responde de la calidad de un dominio de datos |
| **CDO** | Chief Data Officer |
| **CDE** (Critical Data Element) | Los campos cuyo error tiene impacto material. No todos los campos merecen el mismo control |
| **Linaje (lineage)** | El recorrido completo del dato desde el origen hasta el informe, con cada transformación documentada |
| **Audit trail** | Registro inmutable de quién cambió qué, cuándo y por qué |
| **Dimensiones de calidad** | Exactitud, completitud, consistencia, puntualidad, validez, unicidad, integridad |

## 10.5 Un fallo típico de BCBS 239, contado como historia

> El informe mensual del comité de riesgos muestra que la exposición al sector energético es de 4.200 M€. El comité aprueba en consecuencia una ampliación de límites.
>
> Tres semanas después se descubre que dos filiales usaban clasificaciones sectoriales distintas: una aplicaba NACE, la otra una taxonomía interna heredada de una adquisición. La exposición real era de 5.800 M€, un 38% superior, y por encima del apetito de riesgo aprobado.
>
> **Ningún modelo falló. Ninguna fórmula estaba mal. Falló el mapeo de una dimensión.**

Esto es exactamente lo que BCBS 239 pretende evitar, y exactamente el tipo de hallazgo que produce el bullet de "data integrity" de la oferta.

## 10.6 El estado actual: la Guía RDARR del BCE

Más de una década después de BCBS 239, **ningún banco significativo cumple plenamente**. El BCE lo constató y en 2024 publicó su **Guía sobre agregación efectiva de datos de riesgo y reporting de riesgos (RDARR)**, endureciendo las expectativas y elevando el asunto a prioridad supervisora.

Citar la guía RDARR en una entrevista es una señal potente de que sigues el tema en tiempo real y no en manuales de hace diez años.

---

# PARTE 11 — Otras normas que deberías conocer

| Norma | Qué es | Por qué te importa |
|---|---|---|
| **EMIR** | European Market Infrastructure Regulation | Obliga a compensar ciertos derivados en CCP, impone márgenes a los no compensados (**UMR**) y exige reportar cada operación a un repositorio de datos. Cambió radicalmente el perfil de CCR de la banca europea |
| **MiFID II / MiFIR** | Mercados de instrumentos financieros | Transparencia y protección al inversor. Tangencial al CCR, pero define el marco de negociación |
| **IFRS 13** | Valoración razonable | La norma contable que **exige** incorporar el riesgo de crédito al valorar derivados. Es la base contable del CVA |
| **IFRS 9** | Instrumentos financieros | Provisiones por pérdida esperada. Convive con el CVA pero no es lo mismo: IFRS 9 es contable y prospectiva sobre crédito; el CVA es valoración de mercado |
| **CRD VI** | Directiva de requisitos de capital | Gobernanza, buffers, facultades supervisoras, sucursales de terceros países |
| **BRRD / SRM** | Resolución bancaria | MREL, TLAC. Contexto, no operativa diaria |
| **ISDA Master Agreement + CSA** | **No es regulación: es contrato** | Pero es lo que hace legalmente posible el netting. Sin una opinión legal favorable sobre la exigibilidad del netting en la jurisdicción de la contrapartida, **no puedes compensar** y la exposición se calcula bruta. Una diferencia enorme |

---

# PARTE 12 — Autoevaluación

Si respondes estas 20 sin mirar, estás preparado para la conversación técnica.

**Conceptos**
1. ¿Por qué la exposición de un derivado es `max(V, 0)` y no simplemente `V`?
2. ¿Por qué el perfil de exposición de un swap tiene forma de joroba y el de un forward no?
3. ¿Qué diferencia hay entre EE y PFE, y para qué se usa cada una?
4. ¿Por qué existe EffEE? Da un ejemplo concreto de producto que lo justifique.
5. ¿Qué captura el factor alpha de 1,4?

**Colateral**
6. ¿Qué son threshold y MTA, y cómo afecta cada uno a la exposición?
7. ¿Por qué un CSA perfecto no reduce la exposición a cero?
8. ¿Cuándo el MPOR es de 20 días en lugar de 10?

**Métodos**
9. Escribe la fórmula del SA-CCR y explica cada término.
10. ¿Por qué el multiplicador del SA-CCR tiene un suelo del 5%?
11. ¿Por qué un banco con IMM aprobado sigue calculando SA-CCR? (tres razones)

**CVA**
12. ¿Cuál es la diferencia entre la medida real y la riesgo-neutral, y dónde se usa cada una?
13. Si el spread de CDS de un cliente pasa de 200 a 400 pb, ¿qué le ocurre al P&L del banco hoy?
14. Explica wrong-way risk específico con un ejemplo.
15. ¿Qué tres enfoques de capital por CVA existen bajo CRR3?

**Regulación y datos**
16. ¿Qué diferencia hay entre un Reglamento y una Directiva de la UE?
17. ¿Qué es el output floor y cuál es su calendario?
18. ¿Qué hecho histórico originó BCBS 239?
19. Nombra las cuatro capacidades de agregación de datos de riesgo (principios 3 a 6).
20. Cita cinco controles de calidad de datos que aplicarías a un fichero de exposición IMM. *(Pista: las desigualdades del apartado 3.7 son un buen punto de partida.)*

---

## Referencias primarias

- **BCBS 279** — *The standardised approach for measuring counterparty credit risk exposures* (2014). Es SA-CCR, y es corto.
- **BCBS 239** — *Principles for effective risk data aggregation and risk reporting* (2013). Unas 20 páginas. Léelo entero.
- **BCBS d424** — *Basel III: Finalising post-crisis reforms* (2017). El origen de CRR3.
- **CRR consolidado**, artículos 271–294 y Título VI. Disponible en EUR-Lex.
- **Guía del BCE sobre RDARR** (2024).
- **Jon Gregory, *The xVA Challenge*.** La referencia del sector. Si compras un solo libro, este.

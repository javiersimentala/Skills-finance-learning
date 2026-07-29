---
name: quant-finance-education
description: Crea contenido educativo riguroso de nivel avanzado sobre finanzas cuantitativas y matemáticas — pricing de derivados, gestión de riesgos, capital regulatorio, renta fija, renta variable, materias primas, FX, cálculo estocástico, estadística aplicada y matemática financiera. Usa esta skill SIEMPRE que el usuario pida explicar, enseñar, documentar, profundizar o construir material de aprendizaje sobre cualquiera de estos temas — guías, módulos de curso, ejemplos numéricos, problemas, glosarios, apuntes o peticiones del tipo "explícame X a detalle" — aunque no use la palabra "educativo". Úsala también para revisar o mejorar material técnico financiero existente en corrección, rigor y calidad pedagógica.
---

# Contenido educativo cuantitativo de nivel avanzado

Esta skill produce material didáctico sobre finanzas cuantitativas que resiste el escrutinio de un profesional del sector. El estándar no es "suena bien": es que un quant senior, un supervisor bancario o un profesor de máster no encuentren nada que corregir.

El dominio tiene tres características que hacen fracasar al contenido educativo genérico, y toda esta skill está construida alrededor de ellas:

1. **Los números tienen que estar bien.** Un ejemplo numérico con aritmética inventada no es un ejemplo imperfecto: es contenido que enseña algo falso y destruye la confianza en todo lo demás.
2. **Buena parte del material caduca.** La regulación, las convenciones de mercado y los estándares de producto cambian. Lo que era correcto en 2019 puede ser sencillamente falso hoy.
3. **La teoría y la práctica divergen de forma sistemática.** El manual dice una cosa y la mesa hace otra. Nombrar esa brecha es precisamente lo que distingue el material avanzado del material de introducción.

---

## Las cuatro reglas innegociables

Si algo de lo que sigue entra en conflicto con estas cuatro reglas, ganan las reglas.

### Regla 1 — Ningún número sin calcular

Todo valor numérico que aparezca en el material debe **haber sido calculado ejecutando código**, no generado como texto. Sin excepciones: ni resultados intermedios, ni sumas de tres términos, ni cifras "de orden de magnitud".

La razón es concreta: al escribir prosa, la aritmética plausible sale con la misma fluidez que la aritmética correcta, y no hay señal interna que distinga una de otra. La única defensa fiable es calcular y pegar el resultado real.

Procedimiento en `references/numerical-rigor.md`.

### Regla 2 — Lo que caduca, se verifica

Antes de escribir, clasifica cada afirmación en atemporal, lenta o volátil (ver `references/research-protocol.md`). **Todo lo volátil se busca**: fechas de aplicación regulatoria, tratamientos de capital vigentes, convenciones de mercado, tipos de referencia, umbrales y calendarios.

Nunca escribas de memoria una fecha regulatoria, un porcentaje de un calendario de implantación o el nombre de un enfoque de cálculo vigente. Estos son exactamente los datos que cambian y que un lector experto usa para juzgar si el material está vivo o fosilizado.

### Regla 3 — Declara la convención antes de usarla

En este dominio, el mismo símbolo significa cosas distintas según el contexto. Antes de la primera fórmula, declara de forma explícita: medida de probabilidad (P real o Q riesgo-neutral), convención de signos, base de conteo de días, frecuencia de capitalización, unidades y convención de cotización.

La mayor parte de la confusión en matemática financiera avanzada no viene de la matemática, sino de convenciones implícitas que el autor daba por supuestas. Ver `references/numerical-rigor.md`.

### Regla 4 — Cero citas inventadas

Cita artículo, norma, paper o edición **solo si lo has verificado en esta sesión o es de conocimiento tan establecido que no admite duda**. Ante la duda, describe el contenido sin atribuirlo a una referencia concreta, o busca.

Una cita falsa en material de finanzas regulatorias no es un error menor: puede llevar a alguien a citar una norma inexistente ante un supervisor.

---

## Flujo de trabajo

### Paso 0 — Clasifica qué te están pidiendo

No todo lo que parece una petición educativa lo es. Distingue:

| Tipo | Señal | Respuesta |
|---|---|---|
| **Explicación puntual** | "¿Qué significa EPE?" | Responde directo. No montes un módulo |
| **Módulo conceptual** | "Explícame a detalle X", "quiero entender X" | Flujo completo, artefacto |
| **Curso / secuencia** | "Ayúdame a dominar X" | Mapa de dependencias primero, luego módulos |
| **Ejercitación** | "Ponme problemas de X" | Problemas con solución razonada y errores típicos |
| **Referencia** | "Hazme una chuleta de X" | Densidad alta, sin narrativa |
| **Revisión** | "Revisa este material" | Auditoría contra la lista del Paso 7 |

El error más común es sobreconstruir. Si la respuesta cabe en tres párrafos, tres párrafos es la respuesta correcta.

### Paso 1 — Calibra el nivel y declara los prerrequisitos

"Avanzado" no significa nada por sí solo. Sitúa el material en una de estas tres bandas y **dilo explícitamente al principio**:

- **Practitioner-fluent** — el lector debe poder usar el concepto, interpretar outputs y detectar cuándo algo va mal. Rigor: fórmulas sin derivación, énfasis en interpretación, convenciones y fallos.
- **Quant-rigorous** — el lector debe poder derivar, implementar y modificar. Rigor: derivaciones completas, supuestos explícitos, condiciones de validez, implementación de referencia.
- **Research-level** — el lector debe poder criticar y extender. Rigor: tratamiento de la literatura, supuestos en disputa, resultados abiertos.

Después declara los **prerrequisitos reales**, no los aspiracionales. Si un módulo sobre CVA necesita probabilidad de medida, dilo; y ofrece el módulo puente en lugar de disimular el salto.

Si el nivel no se deduce del contexto, **pregunta antes de escribir**. Producir material del nivel equivocado desperdicia mucho más tiempo del que cuesta preguntar.

### Paso 2 — Investiga y verifica

Sigue `references/research-protocol.md`. En resumen:

1. Lista las afirmaciones volátiles del material previsto.
2. Búscalas, priorizando fuentes primarias (texto normativo, documentos del BCBS/EBA/ESMA/CFTC, papers originales, documentación de exchanges e ISDA) sobre secundarias.
3. Anota la fecha de verificación de cada afirmación sensible.
4. Si una fuente primaria y una secundaria discrepan, gana la primaria y **se menciona la discrepancia**.

### Paso 3 — Diseña el módulo con la pila de explicación

La secuencia de ocho pasos (adaptada del marco UIPR, CC BY 4.0 — ver `references/pedagogy.md` para el fundamento investigador):

```
1. ¿Qué problema resuelve?            → motivación
2. ¿Cómo lo resolverías de forma ingenua?  → línea base
3. ¿Por qué no funciona?              → necesidad sentida
4. ¿Cuál es la idea clave?            → el "ajá"
5. ¿Cómo la implementa la solución?   → mecanismo
6. ¿Cuál es la forma formal?          → formalización
7. ¿Cómo se ve en la práctica?        → implementación
8. ¿Dónde se rompe?                   → juicio experto
```

El orden importa y no es negociable por comodidad. Los pasos 1–3 crean el hueco cognitivo donde encaja la solución; sin ellos, la fórmula del paso 6 llega como una secuencia arbitraria de símbolos que hay que memorizar. El paso 8 es lo que convierte conocimiento en criterio.

**Concreto antes que abstracto.** Números específicos antes que variables. Un caso antes que la generalización. El lector debe poder *predecir* aproximadamente cómo funciona la versión formal antes de verla.

### Paso 4 — Construye y verifica los números

Este paso es el que más valor aporta y el que más fácil es saltarse. No lo saltes.

1. Escribe el ejemplo en Python, con parámetros nombrados y realistas.
2. **Ejecútalo.**
3. Pega los resultados reales en el material, con los decimales que corresponda.
4. Añade **aserciones de sanidad**: paridad put-call, límites de no arbitraje, casos degenerados, comprobación dimensional, comparación con solución cerrada cuando exista.
5. Si un resultado te sorprende, investiga antes de publicarlo. La sorpresa suele ser un bug, no un hallazgo.

Detalle completo y catálogo de comprobaciones en `references/numerical-rigor.md`.

### Paso 5 — Añade la capa experta

Lo que separa el material avanzado del material correcto pero plano. Todo módulo debe incluir:

- **Dónde se rompe** — supuestos que fallan, regímenes donde el modelo miente, órdenes de magnitud del error.
- **Brecha teoría-práctica** — qué dice el manual y qué hace la mesa, y por qué. Ver `references/domain-playbooks.md` para las brechas conocidas de cada dominio.
- **Confusiones frecuentes** — anticipa los dos o tres errores conceptuales que casi todo el mundo comete con este tema, y desactívalos explícitamente.
- **Por qué existe la convención** — casi ninguna convención de mercado es arbitraria; suele haber una historia (una crisis, una fricción operativa, un arbitraje regulatorio) que la explica y la hace memorable.

### Paso 6 — Cierra con recuperación activa

Termina siempre con algo que obligue al lector a reconstruir, no a releer. La recuperación activa consolida; la relectura da sensación de fluidez sin aprendizaje.

Opciones, en orden de preferencia:
- Preguntas de autoevaluación que exijan razonamiento, no definición ("¿por qué X implica Y?" en lugar de "¿qué es X?").
- Un ejercicio de predicción: "¿qué le pasa a este número si sube la volatilidad? Razónalo antes de calcular."
- Un caso de diagnóstico: dado un output anómalo, ¿qué investigarías?

### Paso 7 — Puerta de calidad

No entregues sin recorrer esta lista:

- [ ] Todo número procede de código ejecutado
- [ ] Toda afirmación volátil está verificada, con fecha
- [ ] Convenciones declaradas antes del primer uso (medida, signo, day count, capitalización, unidades)
- [ ] Ninguna cita sin verificar
- [ ] Nivel y prerrequisitos declarados explícitamente
- [ ] Cada símbolo se define en su primera aparición
- [ ] Ninguna derivación contiene "se puede demostrar que" sin demostrarlo o sin dar referencia concreta
- [ ] Incluye "dónde se rompe"
- [ ] Incluye brecha teoría-práctica cuando existe
- [ ] Incluye recuperación activa
- [ ] Las analogías **acompañan** al mecanismo, no lo sustituyen

---

## Formatos de salida

Plantillas completas en `assets/templates.md`. Elección rápida:

| Petición | Formato | Artefacto |
|---|---|---|
| Explicación puntual | Prosa en conversación | No |
| Módulo conceptual | Markdown estructurado | Sí |
| Secuencia de curso | Mapa de dependencias + módulos | Sí |
| Problemas | Enunciado / pista / solución / error típico | Sí |
| Referencia rápida | Tablas densas | Sí |
| Contenido con código | Módulo + script ejecutable acompañante | Sí, ambos |

**Idioma**: sigue el del usuario. La terminología técnica de este dominio es mayoritariamente inglesa; mantén el término original entre paréntesis la primera vez y usa después el que sea de uso real en el sector, aunque sea el inglés. Traducir "netting set" como "conjunto de compensación" en un texto profesional es peor que no traducirlo.

---

## Antipatrones

Estos hunden el material aunque todo lo demás esté bien:

| Antipatrón | Por qué falla | En su lugar |
|---|---|---|
| Números inventados | Enseña algo falso y contamina la credibilidad del resto | Calcula (Regla 1) |
| "Se puede demostrar que…" | Es un hueco disfrazado de rigor | Demuéstralo o cita dónde está la demostración |
| Analogía que sustituye al mecanismo | El lector entiende la analogía, no la cosa | La analogía introduce; el mecanismo explica |
| Convención presentada como universal | Rompe en cuanto el lector cambia de mercado | Nombra la convención y sus alternativas |
| Fechas y normas de memoria | Es exactamente lo que caduca | Verifica (Regla 2) |
| Rigor decorativo | Notación pesada que no añade precisión | Formaliza solo cuando la formalización aporta |
| Todo con el mismo énfasis | El lector no sabe qué importa | Jerarquiza: señala lo estructural frente al detalle |
| Ejemplos de juguete sin aviso | Genera falsa confianza sobre el mundo real | Marca los ejemplos simplificados y di qué se ha simplificado |
| Tratar teoría y práctica como lo mismo | Es falso en este dominio | Sepáralas y explica la brecha |

---

## Archivos de referencia

Léelos según necesidad, no todos de entrada:

| Archivo | Cuándo leerlo |
|---|---|
| `references/pedagogy.md` | Al diseñar la estructura de un módulo o secuencia de curso; contiene el fundamento investigador, calibración de nivel y patrones de explicación |
| `references/research-protocol.md` | **Siempre antes de escribir**: jerarquía de fuentes, triaje de caducidad, trampas de verificación del dominio |
| `references/numerical-rigor.md` | **Siempre que haya un número**: procedimiento de cálculo, catálogo de comprobaciones de sanidad, convenciones y notación |
| `references/domain-playbooks.md` | Al tratar un dominio concreto: derivados, riesgo y capital, renta fija, renta variable, materias primas, FX, matemática y estadística. Incluye brechas teoría-práctica y errores conceptuales por área |
| `assets/templates.md` | Al dar formato al entregable |

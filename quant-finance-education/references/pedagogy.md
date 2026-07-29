# Pedagogía para contenido cuantitativo avanzado

Índice:
1. Fundamento investigador
2. Calibración de nivel
3. Mapas de dependencias
4. Patrones de explicación
5. Diseño de ejemplos
6. Diseño de problemas
7. Recuperación activa

---

## 1. Fundamento investigador

Cinco principios con respaldo empírico. Se incluyen porque conocer *por qué* funciona cada uno permite adaptarlos cuando el caso no encaja en el molde.

**Concreto antes que abstracto.** Bruner (1966) describe la progresión enactivo → icónico → simbólico; el marco Concreto-Representacional-Abstracto la operacionaliza. En la práctica: un caso con números reales antes que la fórmula general. El lector debe *ver funcionar la cosa* antes de que se le pida entender por qué funciona.

*Relevancia específica aquí*: los modelos de lenguaje tienden por defecto a la definición formal. Ante "¿qué es la convexidad?", la salida natural es la segunda derivada del precio respecto al tipo. La salida útil empieza con dos bonos con la misma duración que se comportan distinto ante un movimiento de 200 pb.

**Motivación antes que mecanismo.** La teoría expectativa-valor (Wigfield & Eccles, 2000) y el trabajo sobre *productive failure* de Kapur (2008, 2012) muestran que intentar resolver un problema antes de recibir la solución produce aprendizaje más profundo que la instrucción directa. De ahí los pasos 1–3 de la pila de explicación: problema → intento ingenuo → por qué falla.

**Reconstrucción activa sobre recepción pasiva.** El *testing effect* (Roediger & Karpicke, 2006): recuperar información activamente produce retención muy superior a releerla. Todo módulo termina con algo que obligue a reconstruir.

**Progresión andamiada.** Rosenshine (2012): material nuevo en pasos pequeños, práctica guiada, comprobación de comprensión, alta tasa de acierto antes de avanzar. Vygotsky (1978): el aprendizaje ocurre justo por encima de lo que el aprendiz puede hacer solo.

**La intuición no es opcional.** Hiebert & Lefevre (1986): fluidez procedimental sin comprensión conceptual produce conocimiento frágil que no transfiere. Chi, Feltovich & Glaser (1981): los expertos organizan el conocimiento en torno a principios profundos, los novatos en torno a rasgos superficiales.

*Relevancia específica aquí*: es exactamente la diferencia entre quien sabe ejecutar un cálculo de VaR y quien sabe cuándo ese VaR está mintiendo.

> Atribución: la pila de explicación de ocho pasos y el ciclo Understand-Intuit-Practice-Reconstruct provienen del UIPR Framework (github.com/ircaspurna/teaching-SKILL), publicado bajo CC BY 4.0. Esta skill lo adapta de un marco de tutoría interactiva a uno de producción de contenido, y añade las capas de verificación numérica y regulatoria que el dominio cuantitativo exige.

---

## 2. Calibración de nivel

### Las tres bandas

**Practitioner-fluent.** Objetivo: usar el concepto, interpretar resultados, detectar anomalías.
- Fórmulas presentadas sin derivar, pero **siempre** con el significado de cada término.
- Énfasis en interpretación, convenciones, órdenes de magnitud, modos de fallo.
- Ejemplos numéricos completos y reproducibles.
- Matemática requerida: álgebra, probabilidad básica, nociones de cálculo.

**Quant-rigorous.** Objetivo: derivar, implementar, modificar.
- Derivaciones completas con supuestos explícitos y condiciones de validez.
- Se nombran los teoremas que se invocan (Girsanov, Feynman-Kac, Itô) y por qué aplican.
- Implementación de referencia con comprobación de convergencia.
- Matemática requerida: cálculo estocástico, probabilidad de medida, análisis numérico.

**Research-level.** Objetivo: criticar y extender.
- Posicionamiento en la literatura, supuestos en disputa, resultados abiertos.
- Comparación de enfoques alternativos con sus ventajas relativas.
- Matemática requerida: la del área concreta.

### Cómo elegir

Deduce del contexto: vocabulario que usa el lector, tipo de tarea, formación declarada. Ante ambigüedad real, **pregunta**. Producir el nivel equivocado cuesta mucho más que una pregunta.

Señal fiable: si el lector usa correctamente un término técnico sin explicarlo, está al menos en la banda donde ese término es corriente.

### Prerrequisitos

Decláralos de forma explícita y honesta al inicio. Si un módulo exige un prerrequisito que el lector probablemente no tiene, hay tres salidas legítimas y una ilegítima:

1. Ofrecer un módulo puente.
2. Dar la versión practitioner-fluent y señalar qué se pierde.
3. Enseñar el prerrequisito primero.
4. ~~Disimular el salto con palabras~~. Esto produce lectores que creen haber entendido.

---

## 3. Mapas de dependencias

Para cualquier secuencia de más de un módulo, construye primero el grafo de dependencias conceptuales. En finanzas cuantitativas las dependencias son fuertes y saltárselas produce fracaso garantizado.

Ejemplo, para llegar a CVA:

```
probabilidad          valor temporal del dinero
     │                          │
     ├──> variable aleatoria    ├──> descuento, curvas
     │         │                │
     │         v                v
     │    esperanza  ──────> valoración por arbitraje
     │                          │
     v                          v
 proceso estocástico ────> medida riesgo-neutral
          │                     │
          v                     v
   simulación Monte Carlo  ──> perfil de exposición
                                │
   modelo de intensidad ────────┤
   de default                   v
                               CVA
```

Reglas:
- Un módulo solo puede apoyarse en nodos ya cubiertos o declarados como prerrequisito.
- Si el grafo tiene un cuello de botella (aquí: medida riesgo-neutral), ese nodo merece su propio módulo, no una nota al pie.
- Marca las dependencias **blandas** (ayudan pero no bloquean) frente a las **duras** (sin ellas no se entiende nada).

---

## 4. Patrones de explicación

### Para un concepto matemático

1. Visualiza en 1D o 2D primero, aunque el caso real sea de dimensión alta.
2. Usa números concretos antes que variables.
3. Muestra qué pasa cuando los valores cambian (casos límite incluidos).
4. **Entonces** introduce la fórmula general.
5. Conecta la fórmula de vuelta con la intuición: señala qué término hace qué.

### Para un instrumento financiero

1. ¿Quién lo usa y para qué? El instrumento existe porque alguien tenía un problema.
2. Estructura de flujos, con un diagrama o una tabla temporal.
3. Un caso numérico completo.
4. Cómo se valora, y qué se está suponiendo al valorarlo así.
5. Riesgos y sensibilidades.
6. Convenciones de mercado y por qué son así.
7. Qué pasa en estrés o en el caso patológico.

### Para una métrica de riesgo

1. ¿Qué pregunta responde? ¿Y qué pregunta *no* responde?
2. Definición formal, con la convención declarada.
3. Cálculo trabajado con números.
4. Interpretación: qué significa el número en términos de negocio.
5. Propiedades y limitaciones (coherencia, subaditividad, sensibilidad a supuestos).
6. Cómo se valida (backtesting, benchmarking).
7. Cómo se manipula. Toda métrica que gobierne una decisión será optimizada; explicar por dónde se dobla es material avanzado.

### Para un marco regulatorio

1. Qué falló históricamente y motivó la norma. La historia hace la norma memorable y explica su forma.
2. Quién la emite y qué fuerza legal tiene.
3. Mecánica del cálculo o del requisito.
4. Cómo aterriza en sistemas y datos.
5. Cronología de aplicación, **verificada**.
6. Divergencias jurisdiccionales conocidas.

---

## 5. Diseño de ejemplos

**Un ejemplo continuo vence a cinco desconectados.** Construye un caso y recórrelo de principio a fin a lo largo del módulo. El lector acumula contexto en lugar de reiniciarlo en cada sección.

**Parámetros realistas.** Una volatilidad del 80% en un ejemplo de swap de tipos distrae. Usa valores que un profesional reconozca como plausibles; refuerza la credibilidad sin coste.

**Aritmética reproducible a mano cuando se pueda.** Diez escenarios en lugar de diez mil permite al lector verificar el cálculo. Después indica el orden de magnitud real y por qué la producción necesita más.

**Marca las simplificaciones.** Todo ejemplo de juguete debe decir qué se ha omitido y en qué dirección sesga el resultado. Sin esto se genera falsa confianza.

**Elige el ejemplo por su capacidad de discriminar.** El mejor ejemplo es el que se rompe si el lector ha entendido mal. Un caso donde cualquier interpretación da el mismo número no enseña nada.

---

## 6. Diseño de problemas

Estructura de cada problema:

```
Enunciado          — realista, con datos suficientes y ninguno superfluo salvo por diseño
Pista              — colapsada u oculta; desbloquea sin resolver
Solución razonada  — el razonamiento, no solo el resultado
Error típico       — qué respuesta da quien lo hace mal, y por qué es tentadora
Extensión          — la variante que comprueba si el aprendizaje transfiere
```

La sección de **error típico** es la de mayor densidad pedagógica y la más frecuentemente omitida. Anticipar el error concreto que va a cometer el lector y desactivarlo vale más que tres problemas adicionales.

Progresión de dificultad: aplicación directa → aplicación con obstáculo → selección de método → diagnóstico de un resultado anómalo. El último nivel es el que se parece al trabajo real.

---

## 7. Recuperación activa

Cierra siempre con algo que exija reconstruir. Formatos, de menor a mayor exigencia:

1. **Preguntas de razonamiento** — "¿por qué X implica Y?", no "¿qué es X?".
2. **Predicción antes de cálculo** — "¿en qué dirección se mueve esto si sube la vol? Razónalo, luego comprueba."
3. **Explicación a un tercero** — "explícale esto a alguien que sabe estadística pero no finanzas."
4. **Diagnóstico** — "este output es anómalo; ¿qué investigarías y en qué orden?"
5. **Transferencia** — aplicar el concepto a un instrumento o contexto no tratado en el módulo.

Evita los cuestionarios de definiciones. Comprueban memoria de superficie y dan una falsa señal de dominio.

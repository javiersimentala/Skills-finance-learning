# Rigor numérico, notación y convenciones

Índice:
1. Por qué esto es la regla número uno
2. Procedimiento de verificación
3. Catálogo de comprobaciones de sanidad
4. Presentación de resultados
5. Convenciones que hay que declarar
6. Notación

---

## 1. Por qué esto es la regla número uno

Al escribir prosa, la aritmética plausible se produce con la misma fluidez que la aritmética correcta. No hay señal interna que las distinga: `0,6 × 0,21 = 0,126` y `0,6 × 0,21 = 0,146` se generan con idéntica confianza.

En contenido educativo cuantitativo esto es especialmente destructivo, porque el lector **no puede detectar el error**: está aprendiendo el tema precisamente porque no domina la mecánica. Un número mal no es una errata, es enseñar algo falso. Y cuando el lector lo descubre, no descarta ese número: descarta el documento.

La única defensa fiable es no producir números con prosa. Calcúlalos y pega el resultado real.

---

## 2. Procedimiento de verificación

### Paso 1 — Escribe el cálculo como código

Parámetros nombrados arriba, cálculo debajo, sin constantes mágicas incrustadas.

```python
# Parámetros
notional      = 100_000_000
years         = 5.0
recovery      = 0.40
cds_spread    = 0.0200
discount_rate = 0.03

lgd = 1.0 - recovery
hazard = cds_spread / lgd          # aproximación credit triangle
```

### Paso 2 — Ejecútalo

No pases al paso 3 sin haberlo ejecutado. Este es el punto exacto donde se rompe el proceso si se tiene prisa.

### Paso 3 — Añade comprobaciones de sanidad

Antes de mirar el resultado principal, comprueba lo que sabes que tiene que cumplirse. Ver catálogo en la sección 3.

```python
assert 0 < hazard < 1, "hazard fuera de rango razonable"
assert all(s[i] >= s[i+1] for i in range(len(s)-1)), "supervivencia no monótona"
assert abs(sum(pd_buckets) - (1 - s[-1])) < 1e-10, "las PD no reconstruyen la supervivencia"
```

### Paso 4 — Pega los resultados reales

Copia la salida. No la reescribas de memoria "redondeando un poco": ahí es donde se cuela el error.

### Paso 5 — Contrasta con la intuición

Si el resultado sorprende, investiga **antes** de publicarlo. Una sorpresa es un bug con probabilidad muy superior a un hallazgo.

Preguntas útiles: ¿es del orden de magnitud esperado? ¿tiene el signo correcto? ¿se comporta bien en los casos límite?

### Paso 6 — Entrega el código si el módulo es técnico

Para material de nivel quant-rigorous, acompaña el módulo con el script. Permite al lector reproducir, modificar y comprobar. Es también la forma más honesta de mostrar los supuestos: en el código no se pueden esconder.

---

## 3. Catálogo de comprobaciones de sanidad

Por familia. Aplica las que correspondan.

### Universales
- **Dimensiones y unidades**: ¿el resultado está en las unidades que dices? Confundir puntos básicos con porcentaje es el error más común y el más embarazoso.
- **Signo**: ¿es del signo esperado según la convención declarada?
- **Casos degenerados**: volatilidad cero, tiempo cero, correlación cero o uno, nocional cero. Deben dar el resultado trivial conocido.
- **Monotonía**: si el resultado debe crecer con un parámetro, comprueba que crece.
- **Escalado**: duplicar el nocional debe duplicar lo que es lineal en nocional, y no lo que no lo es.

### Valoración de derivados
- **Paridad put-call** para europeas
- **Límites de no arbitraje**: valor de la opción entre sus cotas conocidas
- **Convergencia**: el resultado Monte Carlo debe converger a la solución cerrada cuando existe; comprueba con error estándar, no solo con el valor puntual
- **Griegas por diferencias finitas** frente a las analíticas
- **Americana ≥ europea**
- **Monotonía en volatilidad** para opciones vanilla

### Renta fija
- **Precio y tipo se mueven en direcciones opuestas**
- **Precio a la par cuando cupón = rendimiento**
- **Duración y convexidad** reproducen aproximadamente el cambio de precio ante un movimiento pequeño; y se separan ante uno grande (eso es precisamente la convexidad)
- **Suma de flujos descontados = precio**, calculado por dos vías distintas

### Riesgo y exposición
- **Desigualdades estructurales**: media ≤ percentil alto; magnitudes efectivas ≥ sus versiones base; exposición ≥ 0
- **Monotonía temporal** donde la definición la impone
- **El colateral reduce la exposición**, nunca la aumenta
- **La compensación reduce la exposición agregada** frente a la suma bruta
- **Coherencia de percentiles**: el percentil 99 ≥ el 95 ≥ la media

### Estadística
- **Probabilidades suman uno**
- **Matriz de covarianzas semidefinida positiva**; comprueba autovalores antes de descomponer
- **Correlaciones en [−1, 1]**
- **Los momentos simulados** reproducen los teóricos dentro del error de muestreo
- **Semilla fijada** en cualquier simulación que aparezca en el material, para que sea reproducible

### Capital
- **Recalcula por dos vías** cuando existan dos métodos
- **Comprueba el orden esperado** entre métodos (el estándar suele ser más conservador que el interno; si sale al revés, hay un error o una explicación que hay que dar)

---

## 4. Presentación de resultados

**Decimales según significado, no según lo que devuelva el intérprete.** Un resultado en euros con seis decimales delata que no se ha pensado. Redondea a lo que tenga sentido y sé consistente.

**Muestra los pasos intermedios** en un ejemplo pedagógico. El valor didáctico está en el recorrido, no en el número final. Una tabla con columnas por etapa vale más que un resultado aislado.

**Separadores de miles y coherencia de formato.** En textos en español, coma decimal y punto de millar; en inglés, al revés. No mezclar dentro de un mismo documento.

**Indica el orden de magnitud en términos de negocio.** "126.000 €, es decir 12,6 pb del nocional" enseña mucho más que "126.000 €". La normalización es lo que permite al lector construir intuición transferible.

**Marca la precisión de las aproximaciones.** Si usas una aproximación, di cuánto se desvía y en qué dirección.

---

## 5. Convenciones que hay que declarar

Antes de la primera fórmula. Esta lista es la causa de la mayor parte de la confusión evitable en matemática financiera avanzada.

| Convención | Por qué importa | Cómo declararla |
|---|---|---|
| **Medida de probabilidad** | Cambia el significado de toda esperanza. La misma fórmula con P o con Q responde a preguntas distintas | "Todas las esperanzas bajo la medida riesgo-neutral Q salvo indicación expresa" |
| **Convención de signos** | Un swap "positivo" puede significar cosas opuestas según desde qué lado se mire | "Valor positivo = a favor de la entidad que calcula" |
| **Base de conteo de días** | Cambia el resultado de forma material y varía por mercado y divisa | "Act/360 para la pata flotante, 30/360 para la fija" |
| **Frecuencia de capitalización** | Continua, anual, semestral: dan números distintos | "Descuento continuo salvo indicación" |
| **Unidades** | Puntos básicos, porcentaje, decimal, unidades monetarias | "Spreads en pb; tipos en decimal" |
| **Convención de cotización** | En FX especialmente: qué divisa es base y cuál cotizada | Declarar el par y su sentido |
| **Perspectiva** | Comprador o vendedor, pagador o receptor, largo o corto | Explícito en el enunciado del ejemplo |
| **Convención temporal** | Fecha de negocio, fecha valor, actual/forward, días hábiles o naturales | Explícito cuando el cálculo depende de ello |

Regla práctica: si has tenido que pararte a pensar cuál de dos convenciones usar, el lector también tendrá esa duda. Decláralo.

---

## 6. Notación

**Consistencia dentro del documento antes que fidelidad a una fuente concreta.** Si dos referencias usan símbolos distintos para lo mismo, elige uno, dilo, y mantenlo.

**Define cada símbolo en su primera aparición.** Sin excepciones. El lector avanzado agradece la disciplina tanto como el principiante.

**Incluye una tabla de notación** en módulos con más de unos pocos símbolos. Ahorra al lector releer para recordar qué era σ en este contexto.

**Distingue tipos visualmente**: escalares, vectores y matrices con convención tipográfica distinta y consistente.

**Subíndices frente a argumentos**: decide si el tiempo es subíndice o argumento y no lo cambies a mitad de documento.

**No introduzcas notación que no vayas a usar más de una vez.** Un símbolo que aparece una sola vez es carga cognitiva sin beneficio; escribe el concepto con palabras.

**Señala las colisiones conocidas.** Cuando un símbolo tiene otro significado habitual en un área contigua, menciónalo. Ahorra confusión real al lector que viene de esa otra área.

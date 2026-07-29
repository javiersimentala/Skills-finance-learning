# Playbooks por dominio

Para cada área: qué hace avanzado al material, las brechas teoría-práctica conocidas, y los errores conceptuales que hay que desactivar explícitamente.

Índice:
1. Derivados y pricing
2. Riesgo de mercado
3. Riesgo de crédito y de contrapartida
4. Capital regulatorio
5. Renta fija
6. Renta variable
7. FX
8. Materias primas
9. Matemática y estadística aplicada
10. Datos e infraestructura

---

## 1. Derivados y pricing

**Qué hace avanzado el material**: tratar el modelo como una convención de cotización, no como una descripción de la realidad. Explicar por qué el mercado usa un modelo que sabe falso.

**Brechas teoría-práctica**
- El modelo canónico de valoración de opciones supone volatilidad constante; el mercado cotiza una superficie de volatilidad. El modelo sobrevive como *función de conversión entre precio y una cantidad comparable*, no como modelo de la realidad.
- El descuento de una sola curva se abandonó tras la crisis financiera: hoy la curva de descuento depende del colateral del contrato.
- La cobertura continua es imposible; la cobertura real es discreta y con costes, y el error de cobertura resultante es una fuente de P&L que ningún modelo idealizado recoge.
- Los ajustes de valoración (la familia XVA) mueven el precio real y no aparecen en la formulación clásica.

**Errores a desactivar**
- Creer que la volatilidad implícita es una previsión de volatilidad futura.
- Confundir medida real y riesgo-neutral, y por tanto interpretar la probabilidad implícita como probabilidad física.
- Tratar las griegas como aditivas a través de subyacentes distintos.
- Ignorar que las griegas de orden superior dominan cuando el subyacente se mueve mucho.
- Suponer que el precio de un derivado exótico es único cuando depende del modelo elegido.

---

## 2. Riesgo de mercado

**Qué hace avanzado el material**: tratar la métrica como una decisión de gobernanza, no solo como un cálculo. Toda métrica que gobierna decisiones acaba siendo optimizada.

**Brechas teoría-práctica**
- Las métricas basadas en cuantiles no dicen nada sobre lo que hay más allá del cuantil, que es justamente donde ocurren las pérdidas que importan.
- El escalado temporal por raíz del horizonte supone independencia serial que los datos no respetan.
- Los datos históricos no contienen el escenario que aún no ha ocurrido; de ahí el papel del stress testing como complemento y no como adorno.
- La liquidez rara vez está en la métrica y suele ser el factor dominante en el episodio real.

**Errores a desactivar**
- Interpretar un cuantil de pérdida como pérdida máxima.
- Ignorar que las métricas basadas en cuantiles no son subaditivas en general, con las consecuencias que eso tiene para la agregación.
- Tratar el número de excepciones de backtesting sin considerar su agrupamiento temporal, que es tan informativo como su recuento.
- Suponer normalidad en retornos financieros y no comprobar las colas.
- Comparar métricas calculadas con horizontes, cuantiles o ventanas distintos.

---

## 3. Riesgo de crédito y de contrapartida

**Qué hace avanzado el material**: la disciplina de medida (real frente a riesgo-neutral) y el hecho de que la exposición sea estocástica y no aditiva.

**Brechas teoría-práctica**
- Las probabilidades de default para capital y para valoración vienen de fuentes distintas y no son intercambiables.
- La correlación adversa entre exposición y solvencia se supone nula en las fórmulas estándar y casi nunca lo es.
- La ejecutabilidad legal de la compensación depende de la jurisdicción y de una opinión legal; sin ella, la matemática del netting no aplica.
- El colateral transforma el riesgo más que eliminarlo: convierte riesgo de crédito a largo plazo en riesgo de mercado en una ventana corta, más riesgo operacional y de liquidez.

**Errores a desactivar**
- Sumar exposiciones de operaciones individuales para obtener la del conjunto. La exposición **no es aditiva**.
- Confundir la métrica usada para límites con la usada para capital.
- Creer que un acuerdo de colateral perfecto lleva la exposición a cero.
- Tratar las entidades legales de un mismo grupo como contrapartidas independientes al medir concentración.
- Ignorar el efecto de las cláusulas contractuales (umbrales, importes mínimos, frecuencias) sobre la exposición residual.

---

## 4. Capital regulatorio

**Qué hace avanzado el material**: entender la norma como un objeto histórico con propósito, no como un conjunto arbitrario de fórmulas. Cada parámetro tiene una razón, casi siempre una crisis.

**Brechas teoría-práctica**
- El capital regulatorio y el capital económico responden a preguntas distintas y difieren de forma sistemática.
- Los estándares internacionales no son ley; lo que aplica es la transposición local, con sus divergencias.
- Los enfoques estandarizados son deliberadamente conservadores; la diferencia con los internos es el incentivo económico del modelo y la razón del escrutinio supervisor.
- El calendario de aplicación real diverge con frecuencia del anunciado. **Siempre verificar.**

**Errores a desactivar**
- Citar un estándar internacional como si fuera directamente aplicable en una jurisdicción.
- Dar fechas de entrada en vigor de memoria.
- Confundir obligación de reporting con obligación de capital: pueden tener calendarios distintos.
- Ignorar interacciones entre requisitos (suelos, ratios paralelos, colchones) que hacen que el requisito vinculante no sea el que se está calculando.
- Presentar un cálculo sin decir a qué perímetro se aplica.

---

## 5. Renta fija

**Qué hace avanzado el material**: separar con nitidez el rendimiento como convención de cotización del rendimiento como medida de retorno esperado.

**Brechas teoría-práctica**
- El rendimiento al vencimiento supone reinversión a ese mismo rendimiento, supuesto que casi nunca se cumple.
- La duración es una aproximación de primer orden; su error crece con el tamaño del movimiento y con la opcionalidad embebida.
- Las curvas se construyen por interpolación y bootstrapping, y el método elegido cambia los resultados de forma material.
- La transición de tipos de referencia dejó una capa de material obsoleto que sigue circulando.

**Errores a desactivar**
- Aplicar duración modificada a instrumentos con opcionalidad sin pasar a duración efectiva.
- Tratar un movimiento paralelo de curva como el escenario relevante; los movimientos reales tienen pendiente y curvatura.
- Confundir spread de crédito con exceso de retorno esperado.
- Ignorar la convención de conteo de días al comparar rendimientos entre mercados.
- Suponer que dos bonos con la misma duración se comportan igual: la convexidad los separa.

---

## 6. Renta variable

**Qué hace avanzado el material**: distinguir con rigor entre modelo de valoración, modelo de retornos y realidad empírica.

**Brechas teoría-práctica**
- Los modelos de equilibrio de un solo factor tienen respaldo empírico débil; la práctica usa modelos multifactoriales cuya estabilidad también se discute.
- Los múltiplos de valoración son atajos que incorporan supuestos implícitos de crecimiento y riesgo que rara vez se explicitan.
- El coste de capital es una estimación con incertidumbre amplia que se presenta habitualmente con dos decimales de falsa precisión.
- Los efectos de microestructura dominan en horizontes cortos y son invisibles en el marco de valoración fundamental.

**Errores a desactivar**
- Comparar múltiplos entre sectores o jurisdicciones sin ajustar por estructura de capital, contabilidad y crecimiento.
- Tratar la beta histórica como estimador estable del riesgo prospectivo.
- Confundir volatilidad con riesgo en carteras con asimetría o colas gruesas.
- Ignorar el sesgo de supervivencia en cualquier estudio con series históricas de acciones.
- Presentar el resultado de un descuento de flujos sin análisis de sensibilidad: el valor terminal suele dominar.

---

## 7. FX

**Qué hace avanzado el material**: la disciplina de convención. Casi todo error en FX es un error de convención, no de matemática.

**Brechas teoría-práctica**
- La paridad cubierta de tipos de interés dejó de cumplirse de forma consistente tras la crisis; el diferencial resultante es un objeto de estudio, no un error de medición.
- La paridad no cubierta tiene un historial empírico contrario que sostiene toda una estrategia de inversión.
- Los mercados emergentes tienen fricciones (controles, entregabilidad, liquidez) que rompen el marco estándar.

**Errores a desactivar**
- Invertir el par sin invertir la lógica: qué divisa es base y cuál cotizada.
- Confundir apreciación de una divisa con subida del par.
- Ignorar que el diferencial de tipos determina los puntos forward por arbitraje, no por previsión.
- Tratar contratos no entregables como si fueran forwards ordinarios.
- No declarar en qué divisa está expresado el resultado.

---

## 8. Materias primas

**Qué hace avanzado el material**: entender que el subyacente es físico, y que la física manda sobre la matemática financiera.

**Brechas teoría-práctica**
- Los modelos financieros estándar suponen un activo almacenable sin coste; el almacenamiento real tiene coste, capacidad y a veces es imposible.
- El rendimiento de conveniencia es un residuo que absorbe todo lo que el modelo no explica; tratarlo como parámetro observable es un error.
- La estructura temporal alterna entre regímenes según la disponibilidad física, con efectos grandes sobre el retorno de una posición renovada.
- Los cuellos de botella logísticos y la calidad del producto entregable generan diferenciales que ningún modelo de precio único captura.

**Errores a desactivar**
- Aplicar modelos de renta variable sin adaptar a reversión a la media y estacionalidad.
- Ignorar el efecto de la renovación de posiciones sobre el retorno de largo plazo de un índice.
- Tratar el precio de referencia como el precio que cualquiera puede obtener, ignorando calidad y localización.
- Suponer que el precio no puede ser negativo.

---

## 9. Matemática y estadística aplicada

**Qué hace avanzado el material**: las condiciones de validez. Un teorema enunciado sin sus hipótesis es una trampa.

**Brechas teoría-práctica**
- Los resultados asintóticos se aplican con muestras que no son asintóticas.
- Los contrastes de hipótesis con muestras muy grandes rechazan siempre; el p-valor deja de ser informativo y hay que sustituirlo por tamaño del efecto y diagnóstico gráfico.
- La independencia se supone rutinariamente en series financieras que son persistentes, lo que invalida la inferencia estándar.
- La estimación de correlaciones y matrices de covarianza es inestable en dimensión alta y requiere regularización.

**Errores a desactivar**
- Confundir significación estadística con relevancia práctica.
- Aplicar métodos que suponen normalidad sin comprobarla, o comprobarla con un contraste inadecuado al tamaño muestral.
- Tratar los valores extremos como errores por defecto: en riesgo, la cola suele ser la señal.
- Ignorar la multiplicidad de contrastes.
- Diferenciar una serie estacionaria en tendencia, introduciendo estructura espuria.
- Interpretar correlación como dependencia completa: la correlación lineal no captura dependencia de cola.

---

## 10. Datos e infraestructura

**Qué hace avanzado el material**: reconocer que en instituciones reales el cuello de botella casi nunca es el modelo, sino el dato que lo alimenta.

**Brechas teoría-práctica**
- Los modelos se publican con datos limpios; la producción tiene datos ausentes, obsoletos, duplicados y mal mapeados.
- La reproducibilidad histórica exige historificar las dimensiones, no solo los hechos; sin ello no se puede reconstruir un informe pasado.
- El linaje del dato es un requisito supervisor en entornos regulados, no una buena práctica opcional.
- Las claves de agregación (grupo económico, sector, país de riesgo) son donde se esconden los errores materiales, y son un problema de datos, no de modelo.

**Errores a desactivar**
- Presentar un pipeline sin controles de calidad como si estuviera terminado.
- Reconciliar con uniones internas, que ocultan precisamente los registros ausentes.
- Ignorar el sesgo de datos: las series históricas de mercado tienen supervivencia, revisiones y huecos.
- Tratar los ajustes manuales como excepciones sin registrar, cuando su trazabilidad es un requisito.
- Suponer que un modelo correcto produce un resultado correcto: el resultado es correcto si el dato de entrada lo era.

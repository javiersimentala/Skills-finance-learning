# Protocolo de investigación y verificación

Índice:
1. Triaje de caducidad
2. Jerarquía de fuentes
3. Catálogo de lo que hay que verificar siempre
4. Trampas conocidas del dominio
5. Cómo registrar la verificación
6. Cuando las fuentes discrepan

---

## 1. Triaje de caducidad

Antes de escribir, clasifica cada afirmación. Determina si hay que buscar.

### Atemporal — no requiere verificación
Matemática y resultados establecidos: lema de Itô, teorema de Girsanov, paridad put-call, propiedades de la distribución normal, álgebra de la duración, teorema de Euler, aritmética de valor presente.

### Lenta — verificar si el módulo es de nivel alto o si algo suena raro
Derivaciones canónicas, mecánica estándar de productos, taxonomías de riesgo, definiciones ampliamente aceptadas. Cambian por décadas, no por trimestres.

### Volátil — **verificar siempre, sin excepción**
- Fechas de aplicación y calendarios de implantación regulatoria
- Qué enfoques de cálculo están vigentes, derogados o pendientes
- Umbrales, ponderaciones, factores supervisores, calibraciones
- Tipos de referencia y su estado (transiciones, ceses, sustitutos)
- Convenciones de mercado y de compensación
- Requisitos de reporting y versiones de plantillas
- Cualquier cifra de mercado (niveles, spreads, volatilidades, tamaños)
- Estado institucional (quién supervisa qué, qué entidades están en qué lista)

**Regla operativa**: si una afirmación contiene un año, un porcentaje regulatorio, un nombre de norma o la palabra "actualmente", es volátil.

---

## 2. Jerarquía de fuentes

De mayor a menor autoridad. Sube todo lo que puedas antes de escribir.

**Nivel 1 — Primarias normativas y contractuales**
Texto legal consolidado (EUR-Lex para normativa UE), documentos del emisor del estándar (BCBS, IOSCO, FSB), autoridades sectoriales (EBA, ESMA, BCE, Banco de España, FCA, SEC, CFTC), definiciones y protocolos de ISDA, reglamentos de mercados y cámaras, especificaciones de contrato de los exchanges.

**Nivel 2 — Primarias académicas y técnicas**
Papers originales, documentación técnica de bibliotecas de referencia (QuantLib), documentos de trabajo de bancos centrales y del BIS.

**Nivel 3 — Secundarias de alta calidad**
Manuales establecidos del sector, notas técnicas de grandes firmas, materiales de organismos de certificación.

**Nivel 4 — Terciarias**
Prensa especializada, blogs de profesionales identificables, wikis. Útiles para orientarse y encontrar el nivel 1. **Nunca como fuente final para nada volátil.**

**Descartar**: contenido de marketing, agregadores de SEO, material sin autoría, respuestas de foro sin referencia.

### Regla de fecha
Para cualquier afirmación volátil, comprueba también si hay algo **posterior** que la modifique. La primera fuente correcta que encuentres puede ser una versión superada. Los aplazamientos, prórrogas y actos delegados son especialmente frecuentes en regulación financiera.

---

## 3. Catálogo de verificación obligatoria

Si el material toca cualquiera de estos puntos, hay que buscar antes de escribir:

**Capital y prudencial**
- Fechas de aplicación de cualquier marco y sus prórrogas
- Enfoques vigentes frente a derogados para cada tipo de riesgo
- Calendarios escalonados y sus porcentajes por año
- Umbrales de elegibilidad y de exención
- Divergencias entre el estándar internacional y su transposición local

**Tipos y curvas**
- Estado de los tipos de referencia y sus sustitutos
- Convenciones de cálculo vigentes en cada divisa
- Curvas de descuento estándar por tipo de colateral

**Productos y mercados**
- Especificaciones de contrato (tamaño, tick, entrega, vencimientos)
- Obligaciones de compensación y de márgenes por categoría de contrapartida
- Horarios, calendarios de liquidación y ciclos de settlement

**Datos y reporting**
- Versiones vigentes de plantillas y taxonomías
- Identificadores y estándares de referencia

**Instituciones**
- Quién supervisa qué, y qué entidades están en qué lista o categoría

---

## 4. Trampas conocidas del dominio

### La versión superada
Mucho material de calidad en internet es correcto para su fecha y falso hoy. Las transiciones de referencia, los cambios de método y las derogaciones dejan una capa gruesa de contenido obsoleto que sigue siendo el primero en aparecer en las búsquedas. **Comprueba siempre la fecha del documento, no solo su calidad.**

### El estándar internacional confundido con la norma local
Un estándar internacional no es ley en ningún sitio hasta que una jurisdicción lo transpone, y casi siempre lo transpone con modificaciones. Afirmar "la norma dice X" sin precisar en qué jurisdicción es una fuente constante de error. Precisa siempre: estándar internacional, norma UE, norma nacional, o práctica de mercado.

### La convención presentada como universal
Casi ninguna convención es universal: varían por divisa, mercado, producto y a veces por contraparte. Antes de escribir "se calcula con base 30/360" pregunta: ¿en qué mercado? Nombra la convención y menciona que existen otras.

### El resultado teórico aplicado fuera de sus condiciones
Casi todo resultado elegante en finanzas matemáticas depende de supuestos que el mercado incumple: mercados completos, ausencia de fricciones, continuidad de trayectorias, liquidez infinita. Enunciar el resultado sin sus condiciones de validez es lo que produce profesionales que aplican fórmulas donde no valen.

### El acrónimo colisionado
Este dominio reutiliza acrónimos sin piedad, y el mismo conjunto de letras significa cosas distintas en áreas contiguas. Ante cualquier acrónimo, confirma el significado en el contexto concreto antes de explicarlo. Si tiene varios significados frecuentes, dilo.

### La cifra plausible
Órdenes de magnitud, tamaños de mercado, número de participantes: son los datos que más fácilmente se generan con apariencia razonable y menos fácilmente se verifican. Si no la has verificado, no la des; o dala como rango cualitativo explícitamente no verificado.

---

## 5. Registro de la verificación

Para material que vaya a usarse más de una vez, incluye al final una nota de vigencia:

```
## Vigencia

Verificado el [fecha].
Afirmaciones sensibles al tiempo en este documento:
- [afirmación] — fuente: [tipo y emisor] — verificado [fecha]
- [afirmación] — fuente: [tipo y emisor] — verificado [fecha]

Revisar si: [evento que invalidaría el material]
```

Esto convierte un documento en un activo mantenible en lugar de una foto fija que envejece en silencio. La línea "revisar si" es la más útil: señala el disparador concreto (una fecha de entrada en vigor, una consulta pública abierta, una transición anunciada).

---

## 6. Cuando las fuentes discrepan

1. **Gana la de mayor nivel.** Un texto normativo vence a un manual.
2. **Gana la más reciente**, si son del mismo nivel y la materia es volátil.
3. **Menciona la discrepancia.** No la resuelvas en silencio: para un lector avanzado, saber que hay desacuerdo es información valiosa.
4. **Distingue desacuerdo de ámbito distinto.** Muchas contradicciones aparentes son dos fuentes hablando de jurisdicciones, fechas o perímetros diferentes. Comprueba esto antes de declarar un conflicto.
5. **Si no se resuelve, dilo.** "Las fuentes consultadas difieren en este punto; la interpretación mayoritaria es X, pero conviene confirmarlo con el equipo responsable" es una frase honesta y útil. Inventar certeza no lo es.

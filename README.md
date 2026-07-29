# Skills-finance-learning

Skill de agente y documentación de referencia para **crear contenido educativo riguroso de nivel avanzado en finanzas cuantitativas**: pricing de derivados, gestión de riesgos, capital regulatorio, renta fija, renta variable, materias primas, FX, cálculo estocástico y estadística aplicada.

---

## Por qué existe

El contenido educativo genérico falla en este dominio por tres razones concretas:

1. **Los números tienen que estar bien.** Un ejemplo numérico con aritmética inventada no es un ejemplo imperfecto: enseña algo falso, y el lector no puede detectarlo porque está aprendiendo el tema precisamente por no dominar la mecánica.
2. **Buena parte del material caduca.** La regulación, las convenciones de mercado y los estándares de producto cambian. Lo correcto en 2019 puede ser sencillamente falso hoy.
3. **Teoría y práctica divergen de forma sistemática.** El manual dice una cosa y la mesa hace otra. Nombrar esa brecha es lo que distingue el material avanzado del introductorio.

La skill está construida alrededor de esas tres realidades.

---

## Contenido

```
Skills-finance-learning/
├── quant-finance-education/          # La skill
│   ├── SKILL.md                      # Reglas núcleo y flujo de trabajo
│   ├── references/
│   │   ├── pedagogy.md               # Fundamento investigador, calibración de nivel
│   │   ├── research-protocol.md      # Jerarquía de fuentes, triaje de caducidad
│   │   ├── numerical-rigor.md        # Verificación de cálculos, convenciones, notación
│   │   └── domain-playbooks.md       # Brechas teoría-práctica por área
│   └── assets/
│       └── templates.md              # Plantillas de entregable
└── docs/                             # Material de estudio producido con este enfoque
    ├── guia_ccr_imm_santander.md     # Referencia densa: CCR/IMM, CVA, regulación, big data
    └── ccr_desde_cero_con_ejemplos.md# Curso desde cero con ejemplos numéricos trabajados
```

---

## Las cuatro reglas innegociables

| # | Regla | Motivo |
|---|---|---|
| 1 | **Ningún número sin calcular** | La aritmética plausible se genera con la misma fluidez que la correcta. La única defensa es ejecutar código y pegar la salida real |
| 2 | **Lo que caduca, se verifica** | Fechas regulatorias, enfoques vigentes, umbrales y convenciones se buscan, nunca se escriben de memoria |
| 3 | **Declara la convención antes de usarla** | Medida P/Q, signos, day count, capitalización, unidades. La mayoría de la confusión en matemática financiera no es matemática |
| 4 | **Cero citas inventadas** | Una norma inexistente citada ante un supervisor no es un error menor |

---

## Instalación

### Claude Code

```bash
git clone https://github.com/<usuario>/Skills-finance-learning.git
cp -r Skills-finance-learning/quant-finance-education ~/.claude/skills/
```

La skill se activa sola por su `description`; no requiere configuración adicional.

### Claude.ai / Claude Desktop

Empaqueta la carpeta y súbela desde la interfaz de skills:

```bash
cd Skills-finance-learning && zip -r quant-finance-education.skill quant-finance-education
```

### Otros agentes

Carga `quant-finance-education/SKILL.md` como instrucciones de sistema y asegúrate de que el agente puede leer `references/` y `assets/` y ejecutar Python.

---

## Uso

Se dispara con lenguaje natural. No hace falta invocarla por nombre:

```
Explícame la convexidad en renta fija
Hazme un módulo sobre cálculo de capital por riesgo de mercado
Enséñame el lema de Itô
Ponme problemas de valoración de swaps
Revisa este material y dime qué está mal
```

---

## Estado

**Versión 0.1 — borrador sin validar.**

La skill está escrita y validada estructuralmente, pero **no se ha probado todavía contra casos reales**. La metodología correcta es: escribir → probar con casos → revisar resultados → reescribir. Hasta completar ese ciclo, esto es una hipótesis bien argumentada, no una skill verificada.

Casos de prueba pendientes:

1. *"Explícame la convexidad en renta fija"* — comprueba concreto-antes-que-abstracto y verificación aritmética
2. *"Hazme un módulo sobre cálculo de capital por riesgo de mercado"* — comprueba si busca fechas regulatorias en lugar de escribirlas de memoria
3. *"Enséñame el lema de Itô"* — comprueba calibración de nivel y declaración honesta de prerrequisitos

---

## Atribución

La pila de explicación de ocho pasos y el fundamento investigador de `references/pedagogy.md` adaptan el **UIPR Framework** de [ircaspurna/teaching-SKILL](https://github.com/ircaspurna/teaching-SKILL), publicado bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Adaptaciones respecto al original: conversión de un marco de tutoría interactiva a uno de producción de contenido, y adición de las capas de verificación numérica, protocolo de investigación regulatoria y playbooks de dominio.

Referencias de investigación educativa citadas en `pedagogy.md`: Bruner (1966), Chi/Feltovich/Glaser (1981), Hiebert & Lefevre (1986), Kapur (2008, 2012), Kolb (1984), Roediger & Karpicke (2006), Rosenshine (2012), Vygotsky (1978), Wigfield & Eccles (2000).

---

## Licencia

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — coherente con la licencia del material del que deriva. Puedes compartir y adaptar con atribución.

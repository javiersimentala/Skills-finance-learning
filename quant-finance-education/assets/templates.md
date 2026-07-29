# Plantillas de salida

Adáptalas; no las sigas de forma mecánica. Un módulo corto no necesita todas las secciones, y forzarlas produce relleno.

---

## A. Módulo conceptual

```markdown
# [Concepto]

**Nivel**: practitioner-fluent | quant-rigorous | research-level
**Prerrequisitos**: [lista honesta]
**Convenciones**: [medida, signos, day count, capitalización, unidades]

## 1. El problema
[Qué problema real resuelve. Qué pasaría si esto no existiera.]

## 2. El intento ingenuo
[Cómo lo resolvería alguien sin conocer la solución. Debe ser razonable.]

## 3. Por qué no funciona
[La limitación concreta. Aquí nace la necesidad de la solución.]

## 4. La idea clave
[El "ajá". Una frase que se pueda recordar.]

## 5. El mecanismo
[Cómo la solución implementa la idea clave.]

## 6. Formalización
[Fórmula. Cada símbolo definido. Supuestos y condiciones de validez explícitos.]

## 7. Ejemplo trabajado
[Números reales, calculados. Pasos intermedios visibles.]

## 8. Dónde se rompe
[Supuestos que fallan, regímenes donde miente, magnitud del error.]

## 9. Teoría frente a práctica
[Qué dice el manual, qué hace el mercado, por qué difieren.]

## 10. Confusiones frecuentes
[Los dos o tres errores que casi todo el mundo comete, desactivados.]

## 11. Comprueba tu comprensión
[Preguntas de razonamiento, no de definición.]

## Vigencia
[Solo si contiene afirmaciones volátiles. Fecha y disparador de revisión.]
```

---

## B. Secuencia de curso

```markdown
# [Tema]: ruta de aprendizaje

**Nivel de destino**: [banda]
**Punto de partida asumido**: [prerrequisitos reales]

## Mapa de dependencias
[Diagrama del grafo conceptual. Marcar dependencias duras y blandas.]

## Módulos
| # | Módulo | Depende de | Resultado de aprendizaje |
|---|---|---|---|
| 1 | | — | Al terminar, el lector puede [verbo observable] |

## Rutas alternativas
[Qué se puede saltar según el punto de partida, y qué se pierde al saltarlo.]

## Hitos de verificación
[Después de qué módulos comprobar el dominio, y cómo.]
```

Los resultados de aprendizaje se escriben con verbos observables: *calcular, derivar, diagnosticar, comparar, criticar*. Nunca *comprender* o *conocer*, que no se pueden comprobar.

---

## C. Ejemplo trabajado

```markdown
### Ejemplo: [qué se calcula]

**Datos**
| Parámetro | Valor | Comentario |
|---|---|---|

**Simplificaciones**: [qué se ha omitido y en qué dirección sesga]

**Paso 1 — [nombre]**
[Fórmula, sustitución, resultado calculado]

**Paso 2 — [nombre]**
...

**Resultado**: [valor] — equivalente a [normalización interpretable]

**Comprobaciones de sanidad**
- [comprobación]: ✓
- [comprobación]: ✓

**Lectura de negocio**: [qué significa este número para quien decide]
```

---

## D. Conjunto de problemas

```markdown
## Problema N — [tema] · [dificultad]

**Enunciado**
[Realista. Datos suficientes, ninguno superfluo salvo por diseño.]

<details><summary>Pista</summary>
[Desbloquea sin resolver.]
</details>

<details><summary>Solución</summary>

**Razonamiento**: [el camino, no solo el resultado]
**Cálculo**: [verificado]
**Resultado**: [valor]

**Error típico**: [qué responde quien lo hace mal, y por qué es tentador]
**Extensión**: [la variante que comprueba transferencia]
</details>
```

Progresión: aplicación directa → aplicación con obstáculo → selección de método → diagnóstico de resultado anómalo.

---

## E. Referencia rápida

Densidad alta, sin narrativa. Tablas antes que prosa. Cada entrada debe ser autocontenida: el lector consulta, no lee de principio a fin.

```markdown
# [Tema] — referencia

## Símbolos
| Símbolo | Significado | Unidades |

## Fórmulas
| Qué calcula | Fórmula | Condiciones de validez |

## Convenciones por mercado
| Mercado | Convención | Nota |

## Relaciones que siempre se cumplen
[Útiles como comprobación de sanidad.]

## Errores frecuentes
| Error | Síntoma | Corrección |
```

---

## F. Módulo con código

Entrega dos artefactos:

1. **El módulo** (plantilla A), con los resultados ya calculados pegados.
2. **El script**, ejecutable, con:
   - Parámetros nombrados arriba, sin constantes incrustadas
   - Semilla fijada si hay simulación
   - Comprobaciones de sanidad como aserciones
   - Comentarios que expliquen el *porqué*, no el *qué*
   - Salida formateada que coincida exactamente con lo que aparece en el módulo

El módulo debe indicar el nombre del script y cómo ejecutarlo.

---

## G. Auditoría de material existente

```markdown
# Revisión: [documento]

## Veredicto
[Una frase: utilizable, utilizable con correcciones, o no utilizable.]

## Errores de corrección
[Lo que está factualmente mal. Prioridad máxima. Con la corrección.]

## Contenido caducado
[Lo que fue correcto y ya no lo es. Con la versión vigente y fuente.]

## Huecos de rigor
[Derivaciones incompletas, supuestos no declarados, convenciones implícitas.]

## Problemas pedagógicos
[Orden, nivel inconsistente, analogías que sustituyen mecanismo, falta de recuperación activa.]

## Qué está bien
[Honesto y específico. Una auditoría que solo señala fallos no es creíble ni útil.]
```

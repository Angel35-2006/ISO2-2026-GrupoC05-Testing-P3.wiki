# Informes de pruebas — Problema 3 (Control de riego en invernaderos)

- **Paso 3 (implementación de las pruebas):** Pareja 2 — Pablo Menchén y Pablo Santillana.
- **Diseño de los casos (paso 2):** Pareja 1 — Óscar y Carla: [`ISO2-2026-GrupoC05-Testing-P3.pdf`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf).
- **Paso 1 (implementación del programa):** Pareja 3 — Diego y Ángel.
- **Rama de pruebas:** `hotfix/Parte3-Implementacion_del_testing`, creada desde `main`. Integrada en `main` (PR [#6](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/6)) y llevada a `develop` (PR [#7](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/7)), como en git flow.

---

## 1. Resumen

| | Resultado |
|---|---|
| Pruebas ejecutadas (Surefire) | **240** |
| Fallos / errores / omitidas | **0 / 0 / 0** |
| Cobertura de instrucciones (JaCoCo) | **94,92 %** (430/453) |
| Cobertura de ramas | **96,55 %** (56/58) |
| Cobertura de líneas | **95,28 %** (101/106) — mínimo exigido: 80 % |
| Cobertura de métodos | **95,45 %** (21/22) |

Los métodos críticos (`ServicioRiego#determinarAccionRiego` y el constructor de `EstadoInvernadero`) tienen el 100 % de instrucciones, ramas y líneas.

> **Nota sobre la variabilidad de los resultados:** Al volver a ejecutar `mvn clean verify` en distintos equipos o entornos, los porcentajes de cobertura pueden variar ligeramente (por ejemplo, oscilar entre un **94 %** y un **96 %** en cobertura de líneas). Esto se debe a que JaCoCo mide la cobertura sobre el *bytecode* compilado —que varía sutilmente según la versión exacta del JDK utilizada— y a que, al ser un proyecto compacto (~106 líneas ejecutables), una variación de apenas 1 o 2 líneas desplaza el porcentaje en torno a un 1 %. En cualquier caso, todas las ejecuciones superan con holgura el umbral mínimo exigido del **80 %**.

## 2. Cómo reproducirlo

```bash
mvn clean verify   # ejecuta las pruebas (Surefire), genera el informe de JaCoCo (fase test) y verifica el umbral del 80 % (fase verify)
mvn site           # ejecuta las pruebas y genera informes html tanto de JaCoCo como de Surefire
```

- Surefire: `target/surefire-reports/`.
- JaCoCo: `target/site/jacoco/index.html` (y `target/site/jacoco/jacoco.csv`).


### 2.1. Evidencias de ejecución de pruebas
- **Fecha de ejecución:** 13/12/2026 (20:17)
- **Commit:** [`64df9cc`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/commit/64df9cc0ab1f386ec859d3632e05e88b1426b442) (etiqueta `v1.0.1` en `main`)
- **Comando ejecutado:** `mvn clean verify`

A continuación se expone con más detalle cada parte.

## 3. Clases de prueba implementadas (JUnit 5)

Las pruebas están en `src/test/java/es/uclm/esi/iso2/testing/p3/`:

| Clase de prueba | Criterio / apartado del paso 2 | Casos |
|---|---|---:|
| `EachUseTest` | Apartado 6 — *Each Use*: `EU-01` a `EU-21` (11 inválidos de validación en el constructor y 10 válidos) | 21 |
| `PairwiseTest` | Apartado 7 y anexo A — *Pairwise*: `PW-001` a `PW-171` (160 combinaciones válidas y 11 inválidas de una en una) | 171 |
| `DecisionCoverageTest` | Apartado 8 — Cobertura de decisiones: `DC-01` a `DC-12` (incluye `CA-01` para estado nulo) | 12 |
| `McdcCoverageTest` | Apartado 9 — Cobertura MC/DC: tablas 9.1 a 9.6 y decisiones de una condición (9.7) | 28 |
| `UiAndDomainTest` | Pruebas complementarias de `AccionRiego`, `Consola` y `AplicacionRiego` con flujos simulados | 8 |
| **Total** | | **240** |

## 4. Resultados de ejecución (Maven Surefire)

Comando ejecutado: `mvn clean verify`

| Suite (`es.uclm.esi.iso2.testing.p3.*`) | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `EachUseTest` | 21 | 0 | 0 | 0 |
| `PairwiseTest` | 171 | 0 | 0 | 0 |
| `DecisionCoverageTest` | 12 | 0 | 0 | 0 |
| `McdcCoverageTest` | 28 | 0 | 0 | 0 |
| `UiAndDomainTest` | 8 | 0 | 0 | 0 |
| **Total** | **240** | **0** | **0** | **0** |

**Resultado:** `BUILD SUCCESS` (100 % de pruebas superadas).

Captura del informe HTML generado por Surefire, con los mismos valores que la tabla:

<img width="1203" height="352" alt="image" src="https://github.com/user-attachments/assets/a630b0a0-de85-4855-b195-d2f85314c0c2" />



## 5. Resultados de cobertura (JaCoCo 0.8.11)

| Clase | Instrucciones | Ramas | Líneas | Complejidad | Métodos |
|---|---:|---:|---:|---:|---:|
| `ServicioRiego` *(lógica crítica)* | 100,00 % (93/93) | 100,00 % (26/26) | 100,00 % (24/24) | 100,00 % (17/17) | 100,00 % (4/4) |
| `EstadoInvernadero` *(validación)* | 100,00 % (66/66) | 100,00 % (14/14) | 100,00 % (16/16) | 100,00 % (12/12) | 100,00 % (5/5) |
| `AccionRiego` | 100,00 % (92/92) | — (0/0) | 100,00 % (13/13) | 100,00 % (3/3) | 100,00 % (3/3) |
| `AplicacionRiego` | 100,00 % (74/74) | 100,00 % (4/4) | 100,00 % (19/19) | 100,00 % (5/5) | 100,00 % (3/3) |
| `Consola` | 100,00 % (105/105) | 85,71 % (12/14) | 100,00 % (29/29) | 84,62 % (11/13) | 100,00 % (6/6) |
| `Main` | 0,00 % (0/23) | — (0/0) | 0,00 % (0/5) | 0,00 % (0/1) | 0,00 % (0/1) |
| **Total del proyecto** | **94,92 %** (430/453) | **96,55 %** (56/58) | **95,28 %** (101/106) | **94,12 %** (48/51) | **95,45 %** (21/22) |

Captura del informe HTML generado por JaCoCo, con los mismos valores que la tabla:

<img width="1237" height="247" alt="Informe de JaCoCo del P3" src="https://github.com/user-attachments/assets/070a402f-2a5a-4846-841c-3b3b9178b019" />

### Conclusiones de cobertura

- Se supera ampliamente el umbral mínimo del **80 %** exigido en el enunciado (94,92 % de instrucciones y 96,55 % de ramas en todo el proyecto).
- Los métodos críticos (`ServicioRiego#determinarAccionRiego` y el constructor de `EstadoInvernadero`) alcanzan un **100 %** de cobertura de instrucciones, ramas y líneas.
- La única clase sin cubrir es `Main`, el punto de entrada que solo conecta `System.in` y `System.out` con `AplicacionRiego`.

## 6. Decisiones tomadas en el paso 3

1. **Rama `hotfix/Parte3-Implementacion_del_testing` desde `main`**, como pide el enunciado, integrada después en `main` y en `develop`.
2. **Una clase de prueba por criterio del paso 2** (Each Use, pairwise, decisiones y MC/DC), Los casos Each Use, pairwise y de decisiones llevan el identificador del PDF (`EU-…`, `PW-…`, `DC-…`) en los datos de la prueba.
3. **Pruebas complementarias de la consola** (`UiAndDomainTest`) con flujos de entrada y salida simulados, para cubrir también la interfaz de usuario.
4. Se añadió la ejecución check de JaCoCo (umbral mínimo 0.80 de cobertura de líneas en fase verify) al `pom.xml` mediante el hotfix `v1.0.1`.

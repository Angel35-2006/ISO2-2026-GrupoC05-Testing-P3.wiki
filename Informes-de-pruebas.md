# Informe de Testing — Problema 3 (Control de Riego en Invernaderos)

- **Repositorio:** `ISO2-2026-GrupoC05-Testing-P3`
- **Rama de pruebas:** `hotfix/Parte3-Implementacion_del_testing`
- **Reparto de trabajo (Grupo C05):**
  - **Paso 1 (Implementación del programa):** Pareja 3 — Ángel y Diego
  - **Paso 2 (Diseño de casos de prueba):** Pareja 1 — Óscar y Carla
  - **Paso 3 (Implementación de pruebas JUnit y cobertura):** Pareja 2 — Pablo Menchén y Pablo Santillana

---

## 1. Clases de prueba implementadas (JUnit 5)

Las pruebas se encuentran en `src/test/java/es/uclm/esi/iso2/testing/p3/`:

| Clase de test | Criterio / Apartado | Casos | Descripción |
|---|---|---:|---|
| `EachUseTest` | Apartado 6 — *Each Use* | 21 | Casos `EU-01` a `EU-21` (11 inválidos de validación en constructor y 10 válidos). |
| `PairwiseTest` | Apartado 7 y Anexo A — *Pairwise* | 171 | Casos `PW-001` a `PW-171` (160 combinaciones válidas y 11 inválidas de uno en uno). |
| `DecisionCoverageTest` | Apartado 8 — Cobertura de decisiones | 12 | Casos `DC-01` a `DC-12` (incluye `CA-01` para estado nulo). |
| `McdcCoverageTest` | Apartado 9 — Cobertura MC/DC | 28 | Tablas MC/DC (`9.1`–`9.6`) y decisiones de una condición (`9.7`). |
| `UiAndDomainTest` | Pruebas complementarias UI y dominio | 8 | Pruebas de `AccionRiego`, `Consola` y `AplicacionRiego` mediante flujos simulados. |
| **Total** | | **240** | |

---

## 2. Resultados de ejecución (Maven Surefire)

Comando ejecutado: `mvn test`

| Suite (`es.uclm.esi.iso2.testing.p3.*`) | Tests ejecutados | Fallos | Errores | Omitidos |
|---|---:|---:|---:|---:|
| `DecisionCoverageTest` | 12 | 0 | 0 | 0 |
| `EachUseTest` | 21 | 0 | 0 | 0 |
| `McdcCoverageTest` | 28 | 0 | 0 | 0 |
| `PairwiseTest` | 171 | 0 | 0 | 0 |
| `UiAndDomainTest` | 8 | 0 | 0 | 0 |
| **Total** | **240** | **0** | **0** | **0** |

**Resultado:** `BUILD SUCCESS` (100 % de pruebas superadas).

---

## 3. Resultados de cobertura (JaCoCo 0.8.11)

Informe generado en `target/site/jacoco/index.html` (`target/site/jacoco/jacoco.csv`):

| Clase | Instrucciones | Ramas | Líneas | Complejidad | Métodos |
|---|---:|---:|---:|---:|---:|
| `ServicioRiego` *(lógica crítica)* | 100,00 % (93/93) | 100,00 % (26/26) | 100,00 % (24/24) | 100,00 % (17/17) | 100,00 % (4/4) |
| `EstadoInvernadero` *(validación)* | 100,00 % (66/66) | 100,00 % (14/14) | 100,00 % (16/16) | 100,00 % (12/12) | 100,00 % (5/5) |
| `AccionRiego` | 100,00 % (92/92) | — (0/0) | 100,00 % (13/13) | 100,00 % (3/3) | 100,00 % (3/3) |
| `AplicacionRiego` | 100,00 % (74/74) | 100,00 % (4/4) | 100,00 % (19/19) | 100,00 % (5/5) | 100,00 % (3/3) |
| `Consola` | 100,00 % (105/105) | 85,71 % (12/14) | 100,00 % (29/29) | 84,62 % (11/13) | 100,00 % (6/6) |
| `Main` | 0,00 % (0/23) | — (0/0) | 0,00 % (0/5) | 0,00 % (0/1) | 0,00 % (0/1) |
| **Total del proyecto** | **94,92 %** (430/453) | **96,55 %** (56/58) | **95,28 %** (101/106) | **94,12 %** (48/51) | **95,45 %** (21/22) |

Imagen del archivo html generado automaticamente por JaCoCo en el que aparece el mismo nivel de cobertura que tenemos en la tabla de arriba
<img width="1237" height="247" alt="image" src="https://github.com/user-attachments/assets/070a402f-2a5a-4846-841c-3b3b9178b019" />


### Conclusiones de cobertura
- Se supera ampliamente el umbral mínimo del **80 %** exigido en el enunciado (`94,92 %` de instrucciones y `96,55 %` de ramas en todo el proyecto).
- Los métodos críticos (`ServicioRiego.determinarAccionRiego` y el constructor de `EstadoInvernadero`) alcanzan un **100 % de cobertura** en instrucciones, ramas y líneas.
- La única clase sin cubrir es `Main` (punto de entrada que únicamente conecta `System.in` y `System.out` con `AplicacionRiego`).
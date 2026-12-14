# ISO2-2026-GrupoC05-Testing-P3 — Control de riego en invernaderos

Problema 3 (ET.02.04): recomendar la acción de riego de un invernadero a partir de la humedad del suelo, la temperatura, la previsión de lluvia y la hora.

| Acción | Condiciones |
|--------|-------------|
| Drenaje de emergencia | Humedad > 60 % y temperatura < 5 ºC |
| Riego crítico | Entre las 12:00 y las 16:00 y humedad < 10 % |
| Posponer riego | Entre las 12:00 y las 16:00 y humedad ≥ 10 % |
| No regar | Humedad < 40 % y previsión de lluvia |
| Riego intenso | Humedad < 20 %, temperatura > 25 ºC y sin lluvia |
| Riego ligero | Humedad entre 20 % y 40 %, temperatura > 25 ºC y sin lluvia |
| Sin acción | No se cumple ninguna regla anterior |

Las reglas se aplican en el orden de la tabla (la primera que se cumple). El resto de decisiones están en la sección «Decisiones de diseño y suposiciones» del [README](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3#readme).

## Reparto (Tabla 1 del enunciado)

| Paso | Qué | Pareja |
|------|-----|--------|
| 1 | Implementación del programa | Pareja 3 — Diego y Ángel |
| 2 | Diseño de los casos de prueba (ejercicio teórico) | Pareja 1 — Óscar y Carla |
| 3 | Pruebas JUnit + Surefire + JaCoCo (rama `hotfix`) | Pareja 2 — Pablo Menchén y Pablo Santillana |

## Estado de la entrega

| Paso | Entregable | Estado |
|------|------------|--------|
| 1 | Código Maven en `develop` → `main` (PR [#1](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/1) y [#2](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/2)), versión [`v1.0.0`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.0) | ✅ Hecho |
| 2 | [`ISO2-2026-GrupoC05-Testing-P3.pdf`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf) | ✅ Hecho |
| 3 | Rama `hotfix/Parte3-Implementacion_del_testing`: 240 pruebas, 0 fallos ([Informes de pruebas](Informes-de-pruebas)). Integrada en `main` (PR [#6](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/6)) y en `develop` (PR [#7](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/7)). Después, rama `hotfix/1.0.1` (regla de cobertura mínima del 80 % en el `pom.xml` y versión 1.0.1), integrada en `main` (PR [#8](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/8)) y en `develop` (PR [#9](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/pull/9)), versión [`v1.0.1`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.1) | ✅ Hecho |

## Enlaces

- [README](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3#readme): compilación, ejecución, estructura y decisiones de diseño.
- [Enunciado (PDF)](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/blob/main/docs/T2_ESP_2026-27v1.1.pdf)
- [Diseño de los casos de prueba (paso 2, PDF)](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf)
- [Informes de pruebas (paso 3)](Informes-de-pruebas)
- Wiki del repositorio principal del equipo: [Parte Testing](https://github.com/Diegoby35/ISO26-ISO2-C105/wiki/Parte-Testing)

## Ramas y versiones

- `main`: versiones publicadas. Versión actual **1.0.1** (`pom.xml` en `1.0.1`, etiqueta y release [`v1.0.1`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.1)). La versión anterior, la del paso 1, es la [`v1.0.0`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.0).
- `develop`: integración del código. Tiene el mismo contenido que `main`.
- `hotfix/Parte3-Implementacion_del_testing`: pruebas del paso 3. Sale de `main` y se integra en `main` y en `develop` (git flow).
- `hotfix/1.0.1`: añade la regla de cobertura mínima del 80 % de JaCoCo y sube la versión a 1.0.1. Se integra en `main` y en `develop` (git flow).

## Qué hay que probar

`es.uclm.esi.iso2.testing.p3.service.ServicioRiego#determinarAccionRiego(EstadoInvernadero estado)` y el constructor de `es.uclm.esi.iso2.testing.p3.domain.EstadoInvernadero`.

## Diseño de los casos de prueba (paso 2)

Documento: [ISO2-2026-GrupoC05-Testing-P3.pdf](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf) (Óscar y Carla).

Contenido: pseudocódigo, unidades de prueba, variables, valores de prueba (clases de equivalencia, valores límite y conjetura de errores), número máximo de casos, Each Use, pairwise, cobertura de decisiones, MC/DC y comentario de resultados.

## Implementación de las pruebas (paso 3)

Pablo Menchén y Pablo Santillana programaron los conjuntos del paso 2 (Each Use, pairwise, decisiones y MC/DC) y pruebas complementarias de la consola: **240 pruebas, 0 fallos, 96,55 % de cobertura de ramas y 100 % en los métodos críticos** (mínimo exigido: 80 %). Detalle en [Informes de pruebas](Informes-de-pruebas).

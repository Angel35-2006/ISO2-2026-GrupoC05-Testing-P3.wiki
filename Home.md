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

Las reglas se aplican en el orden de la tabla (la primera que se cumple). El resto de decisiones están en la sección «Decisiones de diseño» del README.

## Reparto

| Paso | Qué | Quién |
|------|-----|-------|
| 1 | Implementación del programa | Diego y Ángel |
| 2 | Diseño de los casos de prueba (ejercicio teórico) | Óscar y Carla |
| 3 | Pruebas JUnit + Surefire + JaCoCo (rama `hotfix`) | Pablo Menchén y Pablo Santillana |

## Enlaces

- [README](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3#readme): compilación, ejecución, estructura y decisiones de diseño.
- [Enunciado (PDF)](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/blob/main/docs/T2_ESP_2026-27v1.1.pdf)
- Diseño de los casos de prueba (paso 2, PDF, Óscar y Carla): [ISO2-2026-GrupoC05-Testing-P3.pdf](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf)
- [Informes de pruebas](Informes-de-pruebas)
- Versión publicada: [`v1.0.0`](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.0)

## Qué hay que probar

`es.uclm.esi.iso2.testing.p3.service.ServicioRiego#determinarAccionRiego(EstadoInvernadero estado)` y el constructor de `es.uclm.esi.iso2.testing.p3.domain.EstadoInvernadero`.

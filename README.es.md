# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Pruebas de portabilidad de modelos de código abierto para flujos de trabajo de IA reales.**

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Última versión: [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## Resumen

Antes de comprometerte con un proveedor, ejecuta el mismo flujo de trabajo con modelos locales, de pesos abiertos, autoalojados y alojados, y mide calidad, latencia, cumplimiento de políticas y el **coste por resultado exitoso**. ModelSwapBench es una herramienta de apoyo a la decisión de sustituir un modelo, no una clasificación ni una prueba de que un modelo sea mejor en general. El ejemplo de inicio rápido usa un proveedor determinista: no descarga modelos ni necesita credenciales de pago.

Este proyecto forma parte del ecosistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) y se puede usar por separado. Linux of AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por la Linux Foundation.

## Funciones

- Definiciones de benchmarks neutrales respecto al proveedor, en YAML/JSON, que son tuyas y puedes editar
- Evaluadores deterministas basados en evidencia; solo se recomienda una sustitución si pasan todas las puertas obligatorias, y los fallos nunca se esconden tras una puntuación agregada
- Coste por resultado exitoso (`cost_per_success`), calculado por precio de tokens o por cómputo estimado; las estimaciones siempre se marcan como tales
- Informe de salida de proveedor (`exit-report`) y plan de enrutamiento de modelos por tarea (`route-plan`)
- Informes portables en JSON, CSV, Markdown y HTML, y un manifiesto de reproducibilidad
- Evidencia `model-swap-evidence.v1` para AI Infrastructure Suite (`swap-evidence`)
- Local primero: los proveedores alojados solo se usan con `--allow-hosted` y si la configuración también lo permite

## Instalación

```bash
python -m pip install modelswapbench
```

## Inicio rápido

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## Limitaciones

- Los resultados son evidencia para una decisión de sustitución, no la prueba de que un modelo sea el mejor.
- Las cifras de coste son estimaciones, no facturación medida.
- Los proveedores deterministas simulan comportamiento; solo las ejecuciones con Ollama o endpoints compatibles con OpenAI reflejan modelos reales. Los endpoints alojados se verifican en CI contra simulaciones sin conexión con la forma de cada proveedor (provider-shaped offline fakes), no contra cuentas reales.
- Con pocos casos, la decisión será de baja confianza o de evidencia insuficiente.
- El adaptador de Forge cubre la capa de proveedores, no toda la orquestación de agentes.

## Seguridad

| Aviso | Afectadas | Corregido en |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): las credenciales y tokens en el `base_url` de un modelo se escribían en los artefactos de ejecución y en los logs | `<= 0.1.0b4` | `0.1.0b5` |

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Documentación completa (en inglés)

Los comandos, la configuración, la API y la lista completa de limitaciones están en el [README](README.md) en inglés.

## Licencia

Distribuido bajo la [Apache License 2.0](LICENSE).

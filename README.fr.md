# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Tests open source de portabilité des modèles pour de vrais workflows d'IA.**

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

Beta · Apache-2.0 · Python 3.11 à 3.13 · Dernière version : [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## Présentation

Avant de vous engager avec un fournisseur, exécutez le même workflow avec des modèles locaux, à poids ouverts, auto-hébergés et hébergés, et mesurez la qualité, la latence, le respect des politiques et le **coût par résultat réussi**. ModelSwapBench est un outil d'aide à la décision pour remplacer un modèle, ni un classement ni la preuve qu'un modèle est meilleur en général. L'exemple de démarrage rapide utilise un fournisseur déterministe : aucun téléchargement de modèle ni identifiant payant n'est nécessaire.

Ce projet fait partie de l'écosystème [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) et s'utilise aussi seul. Linux of AI est un projet indépendant, ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle.

## Fonctionnalités

- Définitions de bancs d'essai neutres vis-à-vis des fournisseurs, en YAML/JSON, qui vous appartiennent et que vous pouvez modifier
- Évaluateurs déterministes fondés sur des preuves ; un remplacement n'est recommandé que si toutes les étapes obligatoires sont validées, et les échecs ne sont jamais masqués par un score agrégé
- Coût par résultat réussi (`cost_per_success`), calculé au prix des jetons ou en coût de calcul estimé ; les estimations sont toujours signalées comme telles
- Rapport de sortie de fournisseur (`exit-report`) et plan de routage des modèles par tâche (`route-plan`)
- Rapports portables en JSON, CSV, Markdown et HTML, et un manifeste de reproductibilité
- Preuves `model-swap-evidence.v1` pour AI Infrastructure Suite (`swap-evidence`)
- Local d'abord : les fournisseurs hébergés ne sont utilisés qu'avec `--allow-hosted` et si la configuration l'autorise aussi

## Installation

```bash
python -m pip install modelswapbench
```

## Démarrage rapide

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## Limites

- Les résultats sont des éléments de décision pour un remplacement, pas la preuve qu'un modèle est le meilleur.
- Les coûts sont des estimations, pas une facturation mesurée.
- Les fournisseurs déterministes simulent un comportement ; seules les exécutions avec Ollama ou des points de terminaison compatibles OpenAI reflètent de vrais modèles. Les points de terminaison hébergés sont vérifiés en CI par rapport à des simulations hors ligne reproduisant leur forme (provider-shaped offline fakes), pas avec de vrais comptes.
- Avec peu de cas, la décision sera peu fiable ou faute de preuves suffisantes.
- L'adaptateur Forge couvre la couche fournisseurs, pas toute l'orchestration des agents.

## Sécurité

| Avis | Versions concernées | Corrigé dans |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): des identifiants et jetons présents dans le `base_url` d'un modèle étaient écrits dans les artefacts d'exécution et les journaux | `<= 0.1.0b4` | `0.1.0b5` |

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Documentation complète (en anglais)

Les commandes, la configuration, l'API et la liste complète des limites figurent dans le [README](README.md) anglais.

## Licence

Distribué sous [Apache License 2.0](LICENSE).

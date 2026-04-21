# Beauty Insights Agent

Système multi-agent d'analyse de tendances beauté, construit avec LangGraph et OpenAI.
Projet portfolio aligné avec les besoins data/IA de L'Oréal.

## Architecture

```
Question NL
     │
     ▼
┌─────────────────┐
│  Agent Analyste │  SQL → pandas → statistiques + graphiques
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Agent Tendances │  NLP → sentiment analysis + keyword themes
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent Rapport  │  Synthèse Markdown orientée business
└─────────────────┘
         │
         ▼
   Rapport + Charts (Streamlit)
```

**Orchestrateur** : LangGraph `StateGraph` avec état partagé entre agents  
**Stack** : Python · LangGraph · OpenAI GPT-4o-mini · SQLite · pandas · Plotly · Streamlit · TextBlob · Faker

## Données

Base SQLite synthétique générée avec Faker (locale `fr_FR`) :
- **30 produits** — 5 catégories (Soin Visage, Maquillage, Parfum, Soin Cheveux, Soin Corps)
- **~450 avis** — notes 1-5 avec textes réalistes en français
- **270 entrées de ventes** — 9 mois de juillet 2025 à mars 2026

## Installation

```bash
cd beauty-insights-agent
pip install -r requirements.txt

# Télécharge les ressources TextBlob (une seule fois)
python -m textblob.download_corpora
```

## Lancement

```bash
streamlit run app.py
# ou double-cliquez sur run.bat (Windows)
```

La base de données est créée automatiquement au premier lancement.

## Tests

```bash
# Tests unitaires uniquement (pas d'appel API)
pytest tests/ -v -m "not integration"

# Tests complets (appels OpenAI)
pytest tests/ -v
```

## Structure du projet

```
beauty-insights-agent/
├── .env                     ← Clé API OpenAI
├── config.py                ← Configuration centralisée
├── app.py                   ← Interface Streamlit
├── data/
│   └── generate_data.py     ← Génération des données Faker
├── tools/
│   ├── database.py          ← Outils SQL (execute_sql, get_schema, compute_statistics)
│   ├── nlp.py               ← Outils NLP (analyze_sentiment, extract_themes)
│   └── viz.py               ← Outils visualisation (Plotly)
├── agents/
│   ├── analyst.py           ← Agent Analyste (SQL)
│   ├── trends.py            ← Agent Tendances (NLP)
│   └── reporter.py          ← Agent Rapport
├── orchestrator/
│   └── graph.py             ← Pipeline LangGraph
└── tests/
    └── test_pipeline.py     ← Tests unitaires + intégration
```

## Exemples de questions

- *"Quels sont les produits les moins bien notés ce trimestre ?"*
- *"Quelles tendances émergent dans les avis de soin visage ?"*
- *"Quel est le CA par catégorie sur les 3 derniers mois ?"*
- *"Génère un rapport complet sur les performances produits"*
- *"Quelle est l'évolution des ventes de Parfum mois par mois ?"*

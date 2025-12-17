README – Prévision MLP Hedging Apple + Agent MCP
Objectif

Implémenter une stratégie de hedging sur l’action Apple

Comparer :

	Delta Black–Scholes

	Delta appris par réseau MLP

	Piloter les calculs via un agent MCP (appel d’outils automatique)

Contenu du notebook

	Chargement des données

	Historique des prix Apple (CSV)

	Normalisation du prix (base S₀)

	Modèle de prédiction

	Réseau de neurones MLP (Keras / TensorFlow)

	Entraîné pour approximer le delta optimal

	Modèle sauvegardé (.keras) et rechargé côté serveur

Outils financiers

	predict_delta_bs
	→ delta analytique Black–Scholes

	predict_delta_apple
	→ delta prédit par le modèle MLP

Agent MCP

	Serveur MCP exposant les outils

	Client orchestrate() :

	analyse le prompt

	sélectionne l’outil pertinent

	exécute et renvoie le résultat

Architecture

Serveur

	FastMCP

	Expose les fonctions de calcul (delta BS, delta deep, tests)

Client

	Démarre le serveur en stdio

	Découvre dynamiquement les outils

	Appelle l’outil adapté au prompt

Exemple d’utilisation
Prompt :
Can you give me the delta to buy tomorrow with target_date "2017-06-19" ?

Réponse :
{
  "date_used": "2017-06-19",
  "close": 36.58,
  "close_norm": 2.37,
  "delta_deep": 0.42
}

Prérequis

	Python ≥ 3.9

	Google Colab (recommandé)

Bibliothèques :

	tensorflow

	numpy

	pandas

	scipy

	mcp

Accès aux fichiers :

	CSV Apple

	Modèle .keras entraîné

Points clés

	Hedging data-driven

Séparation claire :

	calcul financier

	apprentissage

	orchestration agentique

Code modulaire et extensible :

	ajout d’autres actifs

	ajout d’autres stratégies de hedging

À améliorer / Extensions possibles

	Backtest PnL complet

	Gestion des coûts de transaction

	Ajout CVaR / loss asymétrique

	Persistance de session MCP

	Interface Streamlit ou API REST

Auteur

Projet expérimental de hedging quantitatif + IA agentique
Usage pédagogique et recherche.
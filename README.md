# SMS-Garde : détection d'arnaques par SMS

Projet de fin de module — Machine Learning appliqué (Licence 3 DSI).

**Thème :** en Tunisie, beaucoup de gens reçoivent de faux SMS : fausse banque qui demande un code,
faux colis bloqué, faux gain à la loterie, fausse offre d'emploi, faux proche qui a « changé de numéro ».
SMS-Garde est une petite API qui reçoit le texte (ou la capture d'écran) d'un SMS et dit :
quel type d'arnaque, quel risque, et quelle décision prendre (`fiable`, `arnaque`, `revue_humaine` ou `refus`).
Un agent avec outils peut aussi vérifier un lien ou un numéro, consulter des guides de prévention (RAG)
et signaler un numéro, mais **seulement si l'utilisateur le demande**.

## Installation (Windows / PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python -m scripts.entrainer
```

## Lancer l'API

```powershell
uvicorn app.main:app --reload
```

Puis ouvrir http://127.0.0.1:8000/docs pour tester les routes depuis le navigateur.

| Route | Rôle |
|---|---|
| `GET /sante` | mode, modèle, seuil utilisés |
| `POST /analyser` | `{"texte": "..."}` → catégorie, risque, confiance, décision |
| `POST /analyser-capture` | capture PNG/JPEG (2 Mo max) + champ `texte` facultatif |
| `POST /guide` | question → réponse tirée des guides, avec la source citée (RAG) |
| `POST /agent` | message libre → l'agent choisit ses outils (5 tours maximum) |

## Les deux modes (point 1)

Le fichier `.env` choisit le mode. La clé n'est **jamais** écrite dans le code.

- `MODE=simule` (par défaut) : modèle local scikit-learn (TF-IDF + régression logistique),
  entraîné sur `data/entrainement.jsonl` (93 SMS). Aucun réseau, aucune clé.
- `MODE=reel` : LLM distant compatible OpenAI (Groq par défaut). Mettre `LLM_API_KEY` et
  `MODELE` (ex. `llama-3.1-8b-instant`) dans `.env`.

Dans les deux cas, la réponse du modèle doit respecter le même contrat Pydantic `SortieModele`
(`app/schemas.py`). Le reste du code ne sait pas quel fournisseur répond.

## Ce qui correspond à chaque point du guide

| # | Point | Où dans le code |
|---|---|---|
| 1 | API + contrat Pydantic + mode simulé/réel + `.env` | `app/schemas.py`, `app/fournisseurs.py`, `app/config.py` |
| 2 | Énumération (`Categorie`, `Decision`), bornes (`risque` 0–100, `confiance` 0–1, longueur du texte), règles métier R1 et R2 | `app/schemas.py`, `app/regles.py` |
| 3 | Seuil de revue humaine + refus des textes hors sujet, seuil choisi par la mesure | `app/regles.py` (`decider`), `scripts/mesurer.py` |
| 4 | Agent : 5 outils en JSON Schema, `max_tours=5`, signalement bloqué sans demande | `app/outils.py`, `app/agent.py` |
| 5 | Jeu de test annoté de 32 SMS (10 difficiles, 5 à refuser) + script de mesure | `data/test.jsonl`, `scripts/mesurer.py` |
| 6 | Comparaison de deux modèles (une seule variable) | `scripts/comparer.py` |
| Bonus | Image validée par son contenu (413, 415) | `app/images.py` |
| Bonus | RAG avec source + Recall@k + « je ne sais pas » | `app/rag.py`, `data/guides/`, `data/rag_test.jsonl` |
| Bonus | Diagnostic de l'étape qui a échoué | section 3 de `scripts/mesurer.py` |
| Bonus | Latence min / médiane / max sur 20 appels | `scripts/latence.py` |

### Les règles métier (elles décident à la place du modèle)

- **R1 `demande_de_code`** : si le SMS demande d'envoyer un code, un mot de passe, un PIN ou un numéro de carte,
  c'est toujours une arnaque (risque ≥ 95). Exception : les phrases de prévention des vraies banques
  (« ne le communiquez à personne »).
- **R2 `lien_imitation`** : si le SMS cite une marque (banque, poste, opérateur…) et contient un lien
  qui n'est pas un domaine officiel (`data/domaines.json`), c'est toujours une arnaque (risque ≥ 90).

### L'ordre de la décision

1. une règle métier s'applique → `arnaque` ;
2. sinon, confiance < seuil → `revue_humaine` (« je ne sais pas ») ;
3. sinon, catégorie `hors_sujet` → `refus` ; `legitime` → `fiable` ; autre → `arnaque`.

## Mesurer, comparer, chronométrer

```powershell
python -m scripts.mesurer
```

```powershell
python -m scripts.comparer --a logreg --b nb
```

```powershell
python -m scripts.latence
```

```powershell
python -m scripts.demo
```

```powershell
python -m pytest -q
```

En mode réel (avec une clé dans `.env`) :

```powershell
python -m scripts.mesurer --mode reel
```

```powershell
python -m scripts.comparer --mode reel --a llama-3.1-8b-instant --b llama-3.3-70b-versatile
```

Les sorties sont écrites dans le dossier `resultats/`.

## Organisation

```
app/            code de l'API (schémas, fournisseurs, règles, agent, outils, RAG, images)
data/           données d'entraînement, jeu de test, guides du RAG, listes de domaines et numéros
scripts/        entraîner, mesurer, comparer, latence, démo
tests/          tests automatiques (pytest)
resultats/      sorties des scripts de mesure
FICHE.md        fiche d'une page (thème, mesures, seuil)
```

## Limites connues

- Le jeu d'entraînement est petit (93 SMS écrits à la main) : la confiance du modèle local est souvent basse,
  d'où beaucoup de revues humaines.
- Le seuil est choisi sur le jeu de test lui-même (32 exemples) ; avec plus de données il faudrait un jeu de
  validation séparé.
- En mode simulé, la capture d'écran est validée mais pas lue (pas d'OCR) : sans le champ `texte`, elle part
  en revue humaine. En mode réel, un modèle vision recopie le texte.
- Les signalements sont gardés en mémoire (ils disparaissent au redémarrage).

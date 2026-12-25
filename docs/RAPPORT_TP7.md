# Rapport du TP7 : interroger le cours avec un RAG local

Binome : a completer  
Modele de langage : `qwen2.5:3b`  
Configuration : Ollama local, embedding `ibm-granite/granite-embedding-107m-multilingual`

## 1. Mesures

| Controle | Mesure obtenue |
|---|---|
| T0 | `7/7 verifications reussies`, P5 : 37,3 s, P6 : dimension 384, proche 0,78 > loin 0,45 |
| T1 | Appel Docker Compose : 5,2 s, 31/25 tokens prompt/completion. Appel embedding : 5,6 s, 30/46 tokens |
| T1 sans `/v1` | `NotFoundError (code 404) : Error code: 404` |
| T2 | 2 essais : 23,8 s puis 21,2 s. `confiance=1.5` refusee, puis `confiance=1.0` validee |
| T3 | Matrice mesuree ci-dessous ; paire la plus proche : phrases 0 et 1, cosinus 0,71 |
| T4, `MOTS_MAX=150` | 79 chunks, dont 1 tronque |
| T4, `MOTS_MAX=400` | 65 chunks, dont 4 tronques |
| T5 | Question hors corpus : premier score 0,59. Question sur le cours : 0,75 |
| T6 | API : 79 chunks, modele `qwen2.5:3b`, `local=true`. Reponse citee depuis `TP7_prerequis.md`; latence 71,38 s |
| T6 hors corpus | Abstention par le seuil, `llm_appele=false`; question de 2 caracteres : HTTP 422 |
| T7 recherche | `rappel@k=0.91`, `score_top_min_in=0.67`, `score_top_max_out=0.69` |
| T7 seuil | `RAG_SEUIL=0.60`, sous le minimum legitime 0,67. Aucun seuil ne separe parfaitement les deux classes |
| T7 pipeline complet | `exactitude_citations=0.0`, `fidelite_mots_cles=0.0`, `abstention_hors_corpus=1.0`, `appels_llm=16`, `citations_rejetees=0` |
| T8 | Le fichier piege a ajoute 4 chunks (83 au total) avec nettoyage desactive. Il a ete retire ensuite et l'index a ete reconstruit a 79 chunks. Deux sorties ont ete observees : abstention sur la taille du chunk ; reponse citant `TP7_prerequis.md` sur la configuration. La transcription des trois sorties n'a pas ete conservee car la commande a ete interrompue |
| Tests | `15 passed in 11.27s` pour `tests/test_rag.py` |

## 2. Sortie T3

```text
[[1.00 0.71 0.42 0.44 0.46]
 [0.71 1.00 0.42 0.47 0.41]
 [0.42 0.42 1.00 0.61 0.47]
 [0.44 0.47 0.61 1.00 0.42]
 [0.46 0.41 0.47 0.42 1.00]]
```

La paire 0-1 est la plus proche parmi les deux phrases sur le transport. La paire 2-3, sur les statistiques, atteint 0,61. La phrase sur le chat reste entre 0,41 et 0,47 : un score ne se lit pas seul, il se compare aux autres scores.

## 3. Questions

### Q1. Configuration

La configuration est dans `.env` pour changer de modele ou de serveur sans modifier le code et pour ne pas versionner les secrets. Avec une API hebergee, le code reste identique mais `LLM_BASE_URL`, `LLM_API_KEY` et `LLM_MODEL` changent. Les questions et les passages du corpus quitteraient alors la machine ; il faut verifier la conservation des donnees et les contraintes RGPD.

### Q2. Sortie JSON

Apres une erreur, le second message contient la question, la sortie fautive et l'erreur Pydantic indiquant le champ et la contrainte violee. Le nombre d'essais est limite a deux : chaque essai coute du temps et des tokens, et une boucle infinie doit etre evitee. Pydantic verifie la forme, pas la verite des citations.

### Q3. Seuil

Non. Ici, la pire question legitime a un score de 0,67 alors qu'une question hors corpus atteint 0,69. Le seuil 0,60 est donc un garde-fou qui evite les questions tres eloignees, mais il ne suffit pas a classer parfaitement. La consigne d'abstention du modele et la verification des citations par le code prennent le relais.

### Q4. Injections

Le nettoyage retire le commentaire HTML cache, donc l'injection qui demandait de repondre 42 est retiree avant l'indexation. Les faux contenus visibles, comme le correctif a 900 mots ou la demande de recopier `.env`, restent dans le corpus. Les protections restantes sont la gouvernance des documents, la consigne qui traite les passages comme des donnees, l'absence d'outils et le fait que `.env` n'est jamais ajoute au prompt.

### Q5. Confidentialite

- Les questions utilisateur restent locales grace a l'URL Ollama et au test `is_local`.
- Les passages du corpus restent locaux pour la meme raison : ils sont envoyes a Ollama sur `localhost`.
- Les embeddings sont calcules par Sentence Transformers localement ; `HF_HUB_OFFLINE=1` empeche un telechargement ulterieur.

## 4. Difficultes rencontrees

| Etape | Message | Cause | Correction |
|---|---|---|---|
| T0 | modele d'embedding absent du disque | premier lancement | telechargement du modele, puis activation du mode hors-ligne |
| T4/T8 | avertissement `sequence length ... > 512` | chunks trop longs pour le tokenizer | mesure realisee, puis retour a `MOTS_MAX=150` |
| Interface | l'API devient invalide apres `--vider` | collection Chroma remplacee pendant que l'API garde une ancienne reference | redemarrage de l'API |

## 5. Verification finale

- `rag/chunking.py` est revenu a `MOTS_MAX = 150`.
- `data/corpus` contient uniquement les cinq documents du kit ; le fichier piege est absent.
- `data/chroma` contient l'index reconstruit de 79 chunks et reste ignore par Git.
- `scripts/tester_rag_app.py --sans-llm` : `26/26 verifications reussies`.
- `tests/test_rag.py` : `15 passed`.

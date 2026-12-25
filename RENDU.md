# Rendu : Assistant LLM sur AWS

**Étudiante :** Rieba Nouira
**Dépôt :** https://github.com/RiebaNouira/llm-lab
**Voie choisie (partie 6) :** voie B (modèle Colab de l'enseignant, `mon-assistant:v2`)

---

## Étape 2 : Lab 4, CloudFormation

![describe-stacks](rendu/etape2-describe-stacks.png)

![Interface qui répond](rendu/etape2-interface.png)

## Étape 3 : Lab 5, pipeline CI/CD

![Historique des exécutions](rendu/etape-2-history-actions.png)

![Test en échec, deploy ignoré](rendu/etape-3-test-échec.png)

## Étape 4 : Lab 6, modèle affiné

![En-tête de l'interface](rendu/etape-4-header.png)

![Rappel du modèle de base](rendu/etape4-rappel.png)

> À compléter : la ligne de rappel de `eps-assistant`.

## Étape 5 : Lab 7, RAG

Réponse avec ses sources :

![Réponse avec sources](rendu/etape2-interface.png)

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 32,0 % | 82,3 % |
| `eps-assistant` | à compléter | à compléter |

![Rappels](rendu/etape5-rappels.png)

Session TEF :

![Réponse sur la session TEF](rendu/etape5-tef.png)

---

## Partie 1 : registre S3

![Versionnage activé](rendu/evaluation-1-versioning.png)

## Partie 2 : publication de v1

![Contenu du registre](rendu/evaluation-s3-ls.png)

## Partie 4 : questions sur le script

**Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ?**
Il cherche d'abord `NOM:VERSION` dans `ollama list`. Si le modèle y est, il passe directement à la mise à jour du `.env`. Un retour en arrière devient donc très rapide, sans transférer à nouveau environ 2 Go.

**Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ?**
La vérification échoue, le fichier est supprimé et le script s'arrête avec une erreur. Le modèle n'est pas créé et le `.env` n'est pas modifié : l'ancien modèle reste en service.

**Pourquoi le nom `eps-assistant:v1` et non `eps-assistant` ?**
Chaque version a son propre nom dans Ollama. Plusieurs versions peuvent coexister, on sait laquelle est en service, et on peut revenir à l'une d'elles.

## Partie 5 : v1 déployée par le pipeline

![Étape « Déployer le modèle »](rendu/evaluation-1-deploiement-complet.png)

![En-tête de l'interface](rendu/evaluation-1-En-tête.png)

---

## Partie 6 : publication de v2

Voie B.

![Les deux versions dans le registre](rendu/evaluation-s3-ls.png)

## Partie 7 : déploiement de v2 et retour arrière

Premier déploiement de v2 (téléchargement et vérification) :

![Déploiement de v2](rendu/evaluation-2-deploiement-v2.png)

Retour à v1, sans téléchargement :

![Retour à v1](rendu/evaluation-2-v1.png)

Interface avec v2 :

![Interface v2](rendu/evaluation-2-v2.png)

---

## Partie 8 : interface personnalisée

Avant :

![Avant](rendu/evaluation-3-before-8.png)

Après :

![Après](rendu/evaluation-3-after-8.png)

Test en échec (8.5) :

![Test en échec](rendu/evaluation-3-fail.png)

Remarque : j'ai modifié le test avant le titre de la page, c'est pourquoi l'échec porte sur « Assistant de ».

---

## Partie 9 : questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**
Il pèse environ 2 Go, ce qui est trop lourd pour Git et alourdirait chaque clone. Il est stocké dans S3. Le dépôt contient seulement sa description dans `deploy/modele.env` : nom, version, emplacement S3, empreinte SHA-256 et prompt système.

**2. À quoi sert l'empreinte SHA-256 ? Et si le fichier était remplacé dans S3 ?**
Elle permet de vérifier que le fichier téléchargé est exactement celui attendu. Si quelqu'un le remplaçait sans changer `modele.env`, l'empreinte ne correspondrait plus au téléchargement suivant : le déploiement serait annulé et l'ancien modèle resterait en service. Si cette version est déjà dans Ollama, rien n'est téléchargé et le fichier remplacé n'est pas utilisé.

**3. Pourquoi une URL d'envoi plutôt que des identifiants AWS dans Colab ?**
L'URL ne permet que d'envoyer un fichier précis, pendant une durée limitée. Des identifiants collés dans Colab donneraient un accès beaucoup plus large au compte et pourraient rester dans le notebook partagé.

**4. À quoi sert le versionnage du bucket ?**
La version dans le chemin distingue les modèles. Le versionnage du bucket protège un même chemin : si un fichier est écrasé ou supprimé par erreur, on peut récupérer la version précédente.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Et avec 20 versions ?**
v1 était déjà dans Ollama : il n'y avait rien à télécharger, seulement le `.env` à modifier et l'application à redémarrer. Avec 20 versions d'environ 2 Go, le disque se remplirait. Il faudrait garder seulement les dernières versions et supprimer les autres avec `ollama rm`, S3 restant la source de référence.

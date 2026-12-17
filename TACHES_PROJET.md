# Projet Go — Filtres d’images

Objectif : développer un programme Go qui applique des filtres à une image, accélère le calcul avec des goroutines et propose ce traitement à plusieurs clients via TCP.

Ce fichier est un backlog à répartir entre les membres du groupe. Les cases correspondent à du travail restant : aucune fonctionnalité n’est encore déclarée terminée.

## Consignes et périmètre proposé

Le [PDF du cours](<2023 Golang Project.pdf>) demande un algorithme bénéficiant de la concurrence, une application client-serveur TCP et une évaluation des performances. Il présente la progression « local séquentiel → local concurrent → serveur concurrent » ainsi qu’une architecture avec pool de workers. Il prévoit un groupe de 2–3 personnes, conservé entre les projets, et un dépôt contenant `js/`, `go/` et `elm/`.

Les détails suivants sont des choix proposés pour organiser le travail, à valider en équipe. L’ajout de Sobel au périmètre principal est demandé par l’équipe :

| Élément | Première version proposée |
|---|---|
| Utilisation | Ligne de commande |
| Entrée | Une image PNG ou JPEG |
| Sortie | Une image PNG, de mêmes dimensions |
| Filtres | `grayscale` : niveaux de gris ; `blur` : flou moyen par convolution ; `sobel` : détection de contours |
| Paramètre du flou | Rayon entier de 1 à 10 ; valeur par défaut : 1 |
| Sobel | Noyaux 3×3 fixes, conversion interne en niveaux de gris, sortie en intensité de contours ; aucun rayon à fournir |
| Réseau | Une requête et une réponse par connexion TCP, puis fermeture |
| Calcul concurrent | Image découpée en bandes de lignes, nombre de workers configurable |
| Serveur | Une goroutine par connexion, un pool de workers de calcul partagé et borné |
| Hors première version | Interface graphique, site web, comptes utilisateurs, stockage permanent des images |

Un worker est ici une goroutine qui récupère des tâches dans une file et traite des bandes d’image. Le pool partagé limite le nombre de calculs actifs même lorsque plusieurs clients se connectent.

## Répartition et règles de suivi

| Membre | Responsabilité principale |
|---|---|
| Rares | Lecture/écriture des images, filtres et référence séquentielle |
| Najib | Découpage du calcul, concurrence et mesures de performance |
| Chaima | Protocole, client TCP, serveur et intégration réseau |

Cette répartition indique le responsable principal de chaque domaine. Chacun peut contribuer aux autres parties ; les modifications sont relues par un autre membre.

- [ ] **ORG-01 — Tous :** confirmer le périmètre ci-dessus et la répartition des responsabilités entre Rares, Najib et Chaima.
- [ ] **ORG-02 — Tous :** confirmer l’échéance et les modalités de rendu actuelles. La date du PDF, le 5 février 2024, concerne une ancienne session.
- [ ] **ORG-03 — Tous :** vérifier l’inscription du groupe et le dépôt à communiquer sur Moodle selon les consignes actuelles.
- [ ] **ORG-04 — Tous :** créer un tableau GitHub « À faire / En cours / À relire / Terminé » et des issues reprenant les identifiants de ce fichier.
- [ ] **ORG-05 — Tous :** attribuer un responsable et un relecteur à chaque issue, puis dater les jalons J1 à J5 ci-dessous.

**Pour cocher une tâche :** le résultat indiqué fonctionne, la vérification associée a été faite et le travail est intégré au dépôt. Pour une modification de code, un autre membre doit l’avoir relue. Faites des commits courts et compréhensibles, et intégrez régulièrement les contributions.

## 1. Installer l’environnement et créer le dépôt

**Responsables : tous ; coordination : Chaima. Dépendance : aucune.**

- [ ] **ENV-01 — Chaque membre :** installer Go ou corriger son `PATH`. Vérification : `go version` fonctionne dans le terminal utilisé pour développer.
- [ ] **ENV-02 — Chaque membre :** configurer son éditeur et ouvrir un fichier `.go`. Si vous utilisez Go by GoLand, terminer sa configuration et désactiver l’extension Go de la Go Team dans ce workspace pour éviter les doublons.
- [ ] **ENV-03 — Chaque membre :** installer Delve si vous souhaitez utiliser le débogueur ; vérifier qu’un point d’arrêt fonctionne sur un petit programme.
- [ ] **ENV-04 — Chaima :** créer le dépôt GitHub, inviter les membres et créer `js/`, `go/` et `elm/`. Ajouter un fichier de présentation dans les dossiers vides pour qu’ils soient suivis par Git.
- [ ] **ENV-05 — Chaima :** initialiser un module Go dans `go/` avec un nom correspondant à l’URL du dépôt, puis créer l’arborescence proposée ci-dessous.
- [ ] **ENV-06 — Chaima :** ajouter un `.gitignore` excluant les exécutables et les résultats générés ; conserver dans Git les petites images nécessaires aux tests.
- [ ] **ENV-07 — Chaque membre :** cloner le dépôt et exécuter un programme minimal avec `go run`. Vérification : tout le monde travaille sur la même base exécutable.

Arborescence proposée à créer progressivement :

```text
go/
  go.mod
  cmd/
    local/           # programme local séquentiel ou concurrent
    server/          # serveur TCP
    client/          # client TCP
  internal/
    filters/         # algorithmes et calcul par bandes
    processing/      # orchestration séquentielle et pool de workers
    protocol/        # lecture et écriture des messages TCP
  testdata/          # petites images de référence
  docs/             # protocole, architecture et mesures
```

## 2. Fixer les règles communes avant de coder séparément

**Responsables : tous. Dépendance : périmètre validé.**

- [ ] **SPEC-01 — Rares :** écrire les règles des filtres : représentation interne `image.NRGBA`, dimensions conservées, composante alpha conservée au pixel d’origine. Pour les niveaux de gris, utiliser la partie entière de `(299R + 587G + 114B) / 1000` pour les trois canaux RGB.
- [ ] **SPEC-02 — Rares + Najib :** définir le flou : moyenne des canaux RGB dans un carré de côté `2 × rayon + 1`, avec lecture dans l’image source uniquement. Aux bords, ramener les coordonnées hors image au pixel valide le plus proche. Arrondir les moyennes à l’entier inférieur.
- [ ] **SPEC-03 — Rares + Najib :** convenir des fonctions communes : traitement séquentiel, traitement d’une bande et traitement concurrent. Les trois chemins utilisent la même définition des filtres ; les fichiers et les connexions restent gérés en dehors du calcul.
- [ ] **SPEC-04 — Chaima :** écrire `go/docs/protocole.md` : une requête contient le nom du filtre (`grayscale`, `blur` ou `sobel`), le rayon applicable uniquement à `blur` et l’image ; une réponse contient un statut, une éventuelle erreur et l’image résultat. La conversion en gris nécessaire à Sobel est interne au serveur et ne nécessite pas une deuxième requête.
- [ ] **SPEC-05 — Chaima :** préciser le découpage des messages : 4 octets donnant la taille de l’en-tête JSON en ordre réseau, puis cet en-tête, puis exactement le nombre d’octets d’image annoncé dans le champ `image_size`. Une réponse d’erreur annonce une image de taille nulle.
- [ ] **SPEC-06 — Tous :** choisir et documenter les limites : taille maximale d’en-tête, taille maximale d’image encodée, dimensions et nombre de pixels acceptés, nombre de clients actifs et délais de lecture/écriture.
- [ ] **SPEC-07 — Tous :** relire un exemple complet de requête et de réponse et les signatures des fonctions. Vérification : Rares, Najib et Chaima peuvent avancer sans inventer des formats incompatibles.
- [ ] **SPEC-08 — Rares + Najib :** valider la définition de Sobel ci-dessous et la documenter avec les autres filtres. Fixer la même convention de bords, de calcul et de conversion en octets pour les versions séquentielle et concurrente.

### Définition proposée pour Sobel

Utiliser l’intensité définie en SPEC-01 pour calculer deux gradients signés, `Gx` et `Gy`, avec les noyaux suivants. Les colonnes correspondent à x croissant vers la droite, les lignes à y croissant vers le bas ; multiplier les coefficients par les intensités du voisinage dans cet ordre :

```text
Kx = [-1  0  1]       Ky = [-1 -2 -1]
     [-2  0  2]            [ 0  0  0]
     [-1  0  1]            [ 1  2  1]
```

La magnitude est `sqrt(Gx² + Gy²)`. Les noyaux et cette formule sont décrits dans la [documentation OpenCV sur Sobel](https://docs.opencv.org/4.13.0/d2/d2c/tutorial_sobel_derivatives.html). L’algorithme sera implémenté dans le projet en Go.

Choix proposés pour notre sortie : `v = min(255, floor(sqrt(Gx² + Gy²)))`, puis `R = G = B = v`, avec l’alpha du pixel d’origine. Conserver les gradients dans un type signé suffisamment large jusqu’au calcul de la magnitude. Répliquer les pixels aux bords, comme pour le flou. La première version ne fait ni seuillage, ni normalisation par image, ni flou préalable ; elle accepte directement une image couleur. Ces choix permettent des résultats déterministes et une comparaison pixel par pixel entre les versions.

## 3. Livrer le traitement local séquentiel

**Responsable : Rares. Dépendances : ENV-05, SPEC-01 à SPEC-03 et SPEC-08.**

- [ ] **IMG-01 :** lire un PNG et un JPEG, vérifier les dimensions avant le décodage complet, convertir en `image.NRGBA` et produire une erreur compréhensible pour un fichier invalide.
- [ ] **IMG-02 :** écrire une image PNG dans le chemin demandé et remonter les erreurs d’écriture.
- [ ] **IMG-03 :** implémenter `grayscale` en parcourant les pixels sans goroutines. Vérification : une petite image aux valeurs connues donne les valeurs calculées à la main.
- [ ] **IMG-04 :** implémenter `blur` sans goroutines, avec validation du rayon. Vérification : les pixels du centre, des coins et des bords respectent SPEC-02.
- [ ] **IMG-05 :** créer `cmd/local` avec les options `-in`, `-out`, `-filter`, `-radius` et `-mode sequential`. Accepter `grayscale`, `blur` et `sobel` ; préciser que `-radius` concerne uniquement le flou. Afficher une aide et rejeter un filtre inconnu ou un paramètre invalide.
- [ ] **IMG-06 :** ajouter les tests de référence : image 1×1, image uniforme, petite grille colorée et image avec transparence. Vérifier les pixels, les dimensions, l’alpha et l’absence de modification de la source.
- [ ] **IMG-07 :** ajouter deux images d’exemple réutilisables et noter les commandes permettant de générer leurs résultats.
- [ ] **IMG-08 :** préparer le plan d’intensité utilisé par Sobel à partir d’une image couleur, en réutilisant la formule de SPEC-01. Vérifier les valeurs sur une petite grille connue ; conserver séparément l’alpha de la source.
- [ ] **IMG-09 :** implémenter le calcul séquentiel des deux gradients de Sobel avec les noyaux 3×3 de SPEC-08. Vérifier les valeurs signées de `Gx` et `Gy` sur des transitions verticales et horizontales de faible contraste, puis sur leurs inverses.
- [ ] **IMG-10 :** convertir les gradients en image de contours selon SPEC-08 et brancher le filtre `sobel` dans le programme local. Vérifier l’arrondi, la saturation à 255, les dimensions et la conservation de l’alpha.
- [ ] **IMG-11 :** ajouter les tests spécifiques de Sobel : image uniforme et image 1×1 donnant des canaux RGB nuls, image 1×N et N×1, contours horizontaux/verticaux/diagonaux, coins et bords, contraste inversé et transparence. Inclure des valeurs attendues calculées à la main pour éviter de valider uniquement par comparaison entre deux implémentations.

**J1 — Validation :** les tests des trois filtres passent. Depuis `go/`, les commandes suivantes produisent les résultats attendus, y compris les contours avec Sobel :

```bash
go run ./cmd/local -in testdata/sample.png -out result.png -filter blur -radius 2 -mode sequential
go run ./cmd/local -in testdata/sample.png -out contours.png -filter sobel -mode sequential
```

## 4. Ajouter la concurrence au calcul d’une image

**Responsable : Najib, relecture : Rares. Dépendances : SPEC-03 et SPEC-08 ; validation finale après J1.**

- [ ] **CONC-01 :** découper une image en bandes couvrant toutes les lignes exactement une fois. Vérifier une hauteur non divisible par le nombre de bandes et une image plus petite que le nombre de workers.
- [ ] **CONC-02 :** créer une file bornée de tâches et un pool de N workers. Une tâche contient la bande à traiter et un moyen d’indiquer sa fin à la requête concernée.
- [ ] **CONC-03 :** faire lire tous les workers dans la source immuable et écrire chacun uniquement dans sa bande de destination. Pour le flou, lire les lignes voisines jusqu’au rayon choisi ; pour Sobel, lire une ligne voisine au-dessus et au-dessous, même hors de la bande. Répliquer les pixels uniquement aux bords réels de l’image, jamais aux frontières entre bandes.
- [ ] **CONC-04 :** attendre la fin de toutes les bandes avant d’utiliser le résultat. Prévoir l’arrêt du pool et éviter qu’une notification de fin reste bloquée lorsqu’une requête est abandonnée.
- [ ] **CONC-05 :** ajouter `-mode concurrent` et `-workers N` à `cmd/local`, en rejetant les valeurs nulles ou négatives.
- [ ] **CONC-06 :** comparer automatiquement, pixel par pixel, les sorties séquentielle et concurrente pour les trois filtres et plusieurs nombres de workers, dont 1.
- [ ] **CONC-07 :** exécuter les tests avec le détecteur de courses de Go et corriger les accès concurrents incorrects.
- [ ] **CONC-08 :** préparer complètement le plan d’intensité de Sobel avant de soumettre les bandes aux workers, puis le partager en lecture seule. Ajouter un test avec un contour traversant une frontière entre bandes et un autre situé exactement sur cette frontière ; les résultats doivent être identiques à la référence séquentielle, sans raccord visible.

**J2 — Validation :** les résultats sont identiques à J1 pour toutes les configurations testées et aucun accès concurrent incorrect n’est signalé.

## 5. Relier un client et un serveur par TCP

**Responsable : Chaima. Dépendances : SPEC-04 à SPEC-06. Le protocole peut être testé avant que les filtres soient terminés.**

- [ ] **NET-01 :** implémenter dans `internal/protocol` la lecture et l’écriture des requêtes et réponses. Traiter les lectures partielles : un appel à `Read` ne garantit pas la réception d’un message complet.
- [ ] **NET-02 :** tester le protocole avec des messages transmis en plusieurs fragments, des données tronquées, un en-tête invalide et des tailles dépassant les limites.
- [ ] **NET-03 :** créer `cmd/server` avec `-addr`, accepter une connexion et décoder sa requête.
- [ ] **NET-04 :** valider la requête, appeler le traitement séquentiel de J1, encoder le résultat en PNG, l’envoyer au client et fermer la connexion.
- [ ] **NET-05 :** créer `cmd/client` avec `-addr`, `-in`, `-out`, `-filter` et `-radius`. Permettre notamment `-filter sobel` sur une image couleur sans rayon ; transmettre le rayon uniquement pour `blur`. Envoyer le contenu de l’image, puis enregistrer le résultat reçu.
- [ ] **NET-06 :** afficher côté client les erreurs renvoyées par le serveur ; ne pas créer un fichier résultat lorsque la réponse indique un échec.
- [ ] **NET-07 :** ajouter un test d’intégration qui démarre le serveur sur un port disponible, envoie une petite image pour chacun des trois filtres et compare les pixels reçus à la référence séquentielle. Pour Sobel, partir d’une image couleur et vérifier également l’alpha.

**J3 — Validation :** ces commandes, dans deux terminaux ouverts dans `go/`, permettent un aller-retour complet :

```bash
# Terminal 1
go run ./cmd/server -addr 127.0.0.1:9000

# Terminal 2
go run ./cmd/client -addr 127.0.0.1:9000 -in testdata/sample.png -out remote.png -filter blur -radius 2
go run ./cmd/client -addr 127.0.0.1:9000 -in testdata/sample.png -out remote-contours.png -filter sobel
```

## 6. Intégrer le serveur multi-client et le pool partagé

**Responsables : Najib + Chaima. Dépendances : J2 et J3.**

- [ ] **SRV-01 — Chaima :** confier chaque connexion acceptée à une goroutine, avec des variables et des images propres à cette connexion. Une erreur client doit rester locale à cette requête.
- [ ] **SRV-02 — Najib :** créer un seul pool de calcul au démarrage du serveur, puis lui soumettre les bandes des différentes images. Ne pas créer un nouveau pool complet pour chaque client.
- [ ] **SRV-03 — Najib + Chaima :** ajouter les options `-workers` et `-max-clients`, appliquer les limites définies en SPEC-06 et définir le comportement lorsque le serveur est à capacité.
- [ ] **SRV-04 — Chaima :** appliquer des délais de lecture/écriture, fermer les connexions sur tous les chemins de sortie et renvoyer une erreur exploitable pour les requêtes refusées.
- [ ] **SRV-05 — Najib + Chaima :** vérifier qu’un client lent ou déconnecté ne bloque pas durablement le pool ni les autres clients. Les calculs devenus inutiles peuvent être arrêtés ou finir proprement sans bloquer leur notification.
- [ ] **SRV-06 — Najib + Chaima :** ajouter un test avec au moins 5 clients simultanés utilisant des images ou filtres différents, dont au moins une requête pour chacun des trois filtres. Vérifier que chacun reçoit son propre résultat correct.
- [ ] **SRV-07 — Najib + Chaima :** répéter les tests multi-clients et les scénarios d’erreur avec le détecteur de courses ; corriger les blocages et les connexions ou goroutines qui restent actives après les requêtes.

**J4 — Validation :** le serveur traite simultanément plusieurs clients, le nombre de workers reste borné et les résultats restent conformes à J1.

## 7. Mesurer et expliquer les performances

**Responsable : Najib ; Rares fournit les images ; Chaima prépare la charge réseau. Dépendances : J2 pour le calcul, J4 pour le réseau.**

- [ ] **PERF-01 :** constituer un jeu reproductible d’images de différentes tailles, par exemple 256×256, 1024×1024 et 2048×2048. Noter leur provenance ou leur méthode de génération.
- [ ] **PERF-02 :** écrire des benchmarks Go pour mesurer uniquement le calcul, sans lecture de fichier, décodage, encodage ni réseau. Couvrir `grayscale`, `blur` et `sobel`, avec les mêmes images et paramètres dans les deux modes. Pour Sobel, inclure la préparation du plan d’intensité dans les deux mesures ; le rayon ne concerne que le flou.
- [ ] **PERF-03 :** mesurer le séquentiel et le concurrent avec 1, 2, 4 et 8 workers. Répéter les mesures au moins 5 fois et noter le processeur, le nombre de cœurs, la version de Go et les paramètres.
- [ ] **PERF-04 :** mesurer séparément le temps total vu par le client et le débit, en images par seconde, avec 1, 2 et 5 clients simultanés. Inclure un test de saturation de la limite de clients.
- [ ] **PERF-05 :** rédiger `go/docs/performances.md` avec les résultats, leur variabilité et l’accélération `temps séquentiel / temps concurrent`.
- [ ] **PERF-06 :** expliquer les gains et les limites observés : coût des goroutines sur les petites images, influence du rayon, nombre de cœurs, encodage et réseau. Un résultat plus lent doit être expliqué, pas masqué.

Tableau à remplir pour le calcul seul :

| Image | Filtre / rayon | Mode | Workers | Temps médian | Accélération |
|---|---|---|---|---|---|
| … | … | Séquentiel | — | … | 1 |
| … | … | Concurrent | … | … | … |

## 8. Vérifier et préparer le rendu

**Responsables : tous. Dépendances : J4 et mesures terminées.**

- [ ] **FIN-01 — Rares :** rédiger le README avec les prérequis, les commandes d’installation et d’exécution, les filtres disponibles, leurs paramètres et les exemples d’erreur.
- [ ] **FIN-02 — Najib :** documenter le découpage des images, le rôle des channels et de la synchronisation, le pool partagé et la raison pour laquelle deux workers n’écrivent pas dans les mêmes pixels.
- [ ] **FIN-03 — Chaima :** mettre à jour le protocole et documenter les limites, délais et comportements du serveur en cas d’erreur ou de saturation.
- [ ] **FIN-04 — Tous :** depuis `go/`, formater le code, exécuter les vérifications ci-dessous et corriger les problèmes relevés. Les tests réseau doivent être inclus.
- [ ] **FIN-05 — Un membre autre que l’auteur du README :** cloner le dépôt dans un nouveau dossier et suivre uniquement le README pour lancer le serveur, le client et les tests.
- [ ] **FIN-06 — Tous :** préparer une démonstration : image originale, trois filtres dont les contours produits par Sobel, comparaison séquentiel/concurrent, plusieurs clients et un exemple d’erreur correctement gérée.
- [ ] **FIN-07 — Chaque membre :** expliquer à un autre membre les filtres, la concurrence et le protocole. Le cours demande de comprendre le code livré, y compris lorsqu’une aide extérieure a été utilisée.
- [ ] **FIN-08 — Tous :** vérifier les fichiers demandés pour le rendu, intégrer les derniers changements et pousser les commits avant l’échéance confirmée.

Commandes de vérification à lancer depuis `go/` :

```bash
go fmt ./...
go vet ./...
go test ./...
go test -race ./...
go build ./...
go test ./internal/filters ./internal/processing -run '^$' -bench . -benchmem -count 5
```

**J5 — Validation :** le dépôt est reproductible depuis un nouveau clone, les vérifications passent, les performances sont documentées et tous les membres savent expliquer le projet.

## Ordre et travail en parallèle

| Moment | Rares | Najib | Chaima |
|---|---|---|---|
| Démarrage | Environnement et spécification commune | Environnement et spécification commune | Dépôt, environnement et spécification commune |
| Après accord sur les interfaces | Version séquentielle et tests des filtres | Découpage et pool, d’abord avec des tâches de test | Protocole, client et serveur, d’abord avec une réponse de test |
| Après J1 | Vérification des pixels et cas limites | Intégration du calcul concurrent → J2 | Intégration du filtre au réseau → J3 |
| Après J2 et J3 | Tests de bout en bout | Pool partagé et mesures | Serveur multi-client et tests de charge → J4 |
| Fin | README et exemples | Analyse des performances | Reproductibilité et protocole |

Les jalons se valident dans l’ordre **J1 → J2/J3 → J4 → J5**. J2 et J3 peuvent avancer en parallèle. Pour le calcul séquentiel, l’ordre conseillé est `grayscale → blur → sobel`. Les trois filtres font partie du périmètre principal ; ajoutez d’autres filtres seulement après avoir obtenu le service complet et ses mesures.

## Bonus facultatifs, après J5

- [ ] **BONUS-01 :** ajouter un seuil configurable après Sobel pour produire une image de contours binaires, avec une définition précise du seuil et les tests correspondants.
- [ ] **BONUS-02 :** permettre d’enchaîner plusieurs filtres dans une requête, en définissant explicitement leur ordre.
- [ ] **BONUS-03 :** automatiser les tests et la compilation à chaque proposition de modification sur GitHub.

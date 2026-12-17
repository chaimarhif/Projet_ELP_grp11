# Projet Go — Filtres d’images

Objectif : développer un programme Go qui applique des filtres à une image, accélère le calcul avec des goroutines et propose ce traitement à plusieurs clients via TCP.

Ce fichier est un backlog à répartir entre les membres du groupe. Les cases correspondent à du travail restant : aucune fonctionnalité n’est encore déclarée terminée.

## Consignes et périmètre proposé

Le [PDF du cours](<2023 Golang Project.pdf>) demande un algorithme bénéficiant de la concurrence, une application client-serveur TCP et une évaluation des performances. Il présente la progression « local séquentiel → local concurrent → serveur concurrent » ainsi qu’une architecture avec pool de workers. Il prévoit un groupe de 2–3 personnes, conservé entre les projets, et un dépôt contenant `js/`, `go/` et `elm/`.

Les détails suivants sont des choix proposés pour organiser le travail, à valider en équipe. L’ajout de Sobel au périmètre principal est demandé par l’équipe :

| Élément | Première version proposée |
|---|---|
| Utilisation | Ligne de commande |
| Entrée | Une image PNG ou JPEG ; largeur et hauteur de 1 à 4096 pixels ; fichier de 20 Mio maximum |
| Sortie | Une image PNG, de mêmes largeur et hauteur que l’entrée ; aucun redimensionnement |
| Filtres | `grayscale` : niveaux de gris ; `blur` : flou moyen par convolution ; `sobel` : détection de contours |
| Paramètre du flou | Rayon entier de 1 à 10 ; valeur par défaut : 1 |
| Sobel | Noyaux 3×3 fixes, conversion interne en niveaux de gris, sortie en intensité de contours ; aucun rayon à fournir |
| Réseau | Une requête et une réponse par connexion TCP, puis fermeture |
| Calcul concurrent | Image découpée en bandes de lignes, nombre de workers configurable |
| Serveur | Une goroutine par connexion, un pool de workers de calcul partagé et borné |
| Hors première version | Interface graphique, site web, comptes utilisateurs, stockage permanent des images |

Un worker est ici une goroutine qui récupère des tâches dans une file et traite des bandes d’image. Le pool partagé limite le nombre de calculs actifs même lorsque plusieurs clients se connectent.

## Répartition : un seul responsable par pilier

Chaque pilier a un propriétaire unique, responsable de toutes ses tâches, du code produit avec l’IA, de ses tests et de sa documentation. Les autres membres peuvent relire et donner un avis ; les corrections reviennent au propriétaire. Les installations personnelles et la compréhension collective du projet restent nécessaires : le propriétaire du pilier concerné en organise la vérification.

| Pilier | Livrable principal | Responsable unique | Charge indicative |
|---|---|---|---|
| 1 — Environnement et organisation | Dépôt utilisable par les trois membres | Rares | 2 points |
| 2 — Spécifications et interfaces | Règles des images, filtres, fonctions et protocole | Najib | 3 points |
| 3 — Traitement séquentiel | Trois filtres corrects, programme local et tests | Rares | 6 points |
| 4 — Calcul concurrent | Pool réutilisable, traitements par bandes et tests | Najib | 6 points |
| 5 — Client et serveur TCP | Protocole implémenté et aller-retour fonctionnel | Chaima | 6 points |
| 6 — Serveur multi-client | Intégration du pool, limites et tests simultanés | Chaima | 6 points |
| 7 — Performances | Benchmarks, charge réseau et analyse des résultats | Najib | 3 points |
| 8 — Livraison | Documentation finale, vérifications et démonstration | Rares | 4 points |

| Membre | Piliers attribués | Total indicatif |
|---|---|---|
| Rares | 1, 3 et 8 | 12 points |
| Najib | 2, 4 et 7 | 12 points |
| Chaima | 5 et 6 | 12 points |

Les points sont une estimation relative de difficulté et de volume, incluant la vérification du code généré ; ce ne sont ni des heures ni une garantie de durée. Les deux piliers réseau de Chaima incluent les cas d’erreur et l’intégration, d’où une charge comparable aux trois piliers des autres membres. Réévaluez la charge après J1 si nécessaire ; toute réaffectation conserve un seul propriétaire par pilier.

**Travail avec l’IA :** utiliser une branche et une conversation par pilier, en fournissant les spécifications du pilier 2, les tâches concernées et la liste des fichiers à modifier. Demander des changements limités à ce périmètre. Une modification d’interface commune passe par Najib, qui met à jour la spécification avant son intégration. Le responsable doit pouvoir expliquer le code et vérifier ses résultats.

**Pour cocher une tâche :** le résultat indiqué fonctionne, la vérification associée a été faite et le travail est intégré au dépôt. Un autre membre relit les changements sans devenir copropriétaire du pilier. Faites des commits courts et compréhensibles, et intégrez régulièrement les contributions.

## Pilier 1 — Installer l’environnement et créer le dépôt

**Responsable unique : Rares. Dépendance : aucune.**

- [ ] **ORG-01 — Rares :** consigner le périmètre et la répartition par pilier ci-dessus, puis recueillir les éventuelles remarques de Najib et Chaima.
- [ ] **ORG-02 — Rares :** confirmer l’échéance et les modalités de rendu actuelles. La date du PDF, le 5 février 2024, concerne une ancienne session.
- [ ] **ORG-03 — Rares :** vérifier l’inscription du groupe et le dépôt à communiquer sur Moodle selon les consignes actuelles.
- [ ] **ORG-04 — Rares :** créer un tableau GitHub « À faire / En cours / À relire / Terminé » et des issues reprenant les identifiants de ce fichier.
- [ ] **ORG-05 — Rares :** affecter chaque issue au propriétaire de son pilier, désigner un relecteur et dater les jalons J1 à J5.
- [ ] **ENV-01 — Rares :** documenter l’installation de Go et vérifier que chaque membre obtient une version avec `go version` dans son terminal de développement.
- [ ] **ENV-02 — Rares :** documenter la configuration de l’éditeur et vérifier que chacun peut ouvrir un fichier `.go`. Pour Go by GoLand, indiquer comment terminer la configuration et désactiver l’extension Go de la Go Team dans ce workspace.
- [ ] **ENV-03 — Rares :** documenter l’installation facultative de Delve et la vérification d’un point d’arrêt sur un petit programme pour les membres utilisant le débogueur.
- [ ] **ENV-04 — Rares :** créer le dépôt GitHub, inviter les membres et créer `js/`, `go/` et `elm/`. Ajouter un fichier de présentation dans les dossiers vides pour qu’ils soient suivis par Git.
- [ ] **ENV-05 — Rares :** initialiser un module Go dans `go/` avec un nom correspondant à l’URL du dépôt, puis créer l’arborescence proposée ci-dessous.
- [ ] **ENV-06 — Rares :** ajouter un `.gitignore` excluant les exécutables et les résultats générés ; conserver dans Git les petites images nécessaires aux tests.
- [ ] **ENV-07 — Rares :** vérifier que Najib et Chaima peuvent cloner le dépôt et exécuter le programme minimal avec `go run`. Résultat : tout le monde travaille sur la même base exécutable.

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

## Pilier 2 — Fixer les règles communes avant de coder séparément

**Responsable unique : Najib. Dépendance : périmètre établi ; cette rédaction peut commencer pendant le pilier 1.**

- [ ] **SPEC-01 — Najib :** écrire dans `go/docs/specifications.md` les règles des filtres : représentation interne `image.NRGBA`, dimensions conservées, composante alpha conservée au pixel d’origine. Pour les niveaux de gris, utiliser la partie entière de `(299R + 587G + 114B) / 1000` pour les trois canaux RGB.
- [ ] **SPEC-02 — Najib :** définir le flou : moyenne des canaux RGB dans un carré de côté `2 × rayon + 1`, avec lecture dans l’image source uniquement. Aux bords, ramener les coordonnées hors image au pixel valide le plus proche. Arrondir les moyennes à l’entier inférieur.
- [ ] **SPEC-03 — Najib :** définir les signatures et les types échangés entre les modules : traitement séquentiel, traitement d’une bande, création/utilisation/arrêt du pool concurrent. Préciser qui alloue les images et comment sont signalées la fin et les erreurs. Les chemins utilisent la même définition des filtres ; les fichiers et les connexions restent gérés en dehors du calcul.
- [ ] **SPEC-04 — Najib :** écrire `go/docs/protocole.md` : une requête contient le nom du filtre (`grayscale`, `blur` ou `sobel`), le rayon applicable uniquement à `blur` et l’image ; une réponse contient un statut, une éventuelle erreur et l’image résultat. La conversion en gris nécessaire à Sobel est interne au serveur et ne nécessite pas une deuxième requête.
- [ ] **SPEC-05 — Najib :** préciser le découpage des messages : 4 octets donnant la taille de l’en-tête JSON en ordre réseau, puis cet en-tête, puis exactement le nombre d’octets d’image annoncé dans le champ `image_size`. Une réponse d’erreur annonce une image de taille nulle.
- [ ] **SPEC-06 — Najib :** consigner les limites proposées ci-dessous, le comportement en cas de dépassement et les délais réseau. Préciser quels réglages sont configurables et donner un exemple de réponse d’erreur.
- [ ] **SPEC-07 — Najib :** présenter à Rares et Chaima un exemple complet de requête/réponse et les signatures publiques. Traiter leurs remarques et publier une version de référence avant l’intégration des modules.
- [ ] **SPEC-08 — Najib :** documenter la définition de Sobel ci-dessous avec la même convention de bords, de calcul et de conversion en octets pour les versions séquentielle et concurrente.
- [ ] **SPEC-09 — Najib :** préciser le contrat des images : dimensions variables dans les limites ci-dessous, sortie de mêmes dimensions et poids du fichier à distinguer du nombre de pixels. Ajouter les exemples d’acceptation et de refus qui serviront aux tests de Rares et Chaima.

### Tailles d’entrée et de sortie

Il n’est pas nécessaire d’imposer une résolution unique. Une entrée de 1280×720 pixels doit produire une sortie de 1280×720 pixels ; une entrée de 1000×600 donne une sortie de 1000×600. Le traitement des bords prévu pour le flou et Sobel conserve la taille de l’image. Aucune image n’est agrandie, réduite ou recadrée automatiquement.

Il faut distinguer les **dimensions en pixels** du **poids du fichier encodé en octets**. Un JPEG converti en PNG peut produire un fichier plus lourd avec exactement les mêmes dimensions. Les valeurs suivantes sont des limites de départ proposées pour le projet, pas des exigences du PDF ; elles pourront évoluer après les mesures du pilier 7.

| Élément | Valeur de départ | Comportement attendu |
|---|---|---|
| Dimensions d’entrée | `1 ≤ largeur ≤ 4096` et `1 ≤ hauteur ≤ 4096` | Accepter aussi les images rectangulaires et les dimensions impaires ; refuser un dépassement avant le décodage complet |
| Nombre de pixels | Au plus 16 777 216, soit 4096×4096 | Vérifier les dimensions sans débordement arithmétique avant d’allouer les buffers de calcul |
| Fichier d’entrée | Au plus 20 Mio, PNG ou JPEG | Refuser un fichier trop lourd ou un format non pris en charge |
| Dimensions de sortie | Exactement la largeur et la hauteur d’entrée | Vérifier cette égalité pour les trois filtres |
| Format et poids de sortie | PNG ; limite distincte de 80 Mio pour la réponse | Ne pas appliquer la limite d’entrée de 20 Mio au résultat ; renvoyer une erreur si la limite de sortie est dépassée |
| En-tête JSON | Au plus 4 Kio | Vérifier sa longueur annoncée avant d’allouer le buffer de réception |
| Clients actifs | 4 par défaut, réglable avec `-max-clients` | Refuser proprement une connexion supplémentaire lorsque la capacité est atteinte |
| Lecture et écriture réseau | 30 secondes par phase | Armer le délai de réception avant lecture, puis un nouveau délai avant l’envoi du résultat ; le temps de calcul n’est pas un délai réseau |

Un Mio vaut 1 048 576 octets ; un Kio vaut 1024 octets. Les valeurs annoncées dans le protocole sont des nombres d’octets. La mémoire de travail dépend aussi des images décodées, des buffers temporaires et du nombre de clients ; la limite du fichier compressé ne suffit donc pas à elle seule.

Exemples pour les tests : accepter 1×1 et 1001×777 ; accepter la limite de 4096×4096 si le fichier respecte la limite d’entrée ; refuser 4097×100 ; refuser un fichier de 20 Mio + 1 octet. Tester les limites de poids et de dimensions séparément. Les images 256×256, 1024×1024 et 2048×2048 du pilier 7 servent aux comparaisons de performance : ce ne sont pas les seules tailles acceptées.

### Définition proposée pour Sobel

Utiliser l’intensité définie en SPEC-01 pour calculer deux gradients signés, `Gx` et `Gy`, avec les noyaux suivants. Les colonnes correspondent à x croissant vers la droite, les lignes à y croissant vers le bas ; multiplier les coefficients par les intensités du voisinage dans cet ordre :

```text
Kx = [-1  0  1]       Ky = [-1 -2 -1]
     [-2  0  2]            [ 0  0  0]
     [-1  0  1]            [ 1  2  1]
```

La magnitude est `sqrt(Gx² + Gy²)`. Les noyaux et cette formule sont décrits dans la [documentation OpenCV sur Sobel](https://docs.opencv.org/4.13.0/d2/d2c/tutorial_sobel_derivatives.html). L’algorithme sera implémenté dans le projet en Go.

Choix proposés pour notre sortie : `v = min(255, floor(sqrt(Gx² + Gy²)))`, puis `R = G = B = v`, avec l’alpha du pixel d’origine. Conserver les gradients dans un type signé suffisamment large jusqu’au calcul de la magnitude. Répliquer les pixels aux bords, comme pour le flou. La première version ne fait ni seuillage, ni normalisation par image, ni flou préalable ; elle accepte directement une image couleur. Ces choix permettent des résultats déterministes et une comparaison pixel par pixel entre les versions.

## Pilier 3 — Livrer le traitement local séquentiel

**Responsable unique : Rares. Dépendances : ENV-05, SPEC-01 à SPEC-03, SPEC-06, SPEC-08 et SPEC-09.**

- [ ] **IMG-01 — Rares :** lire un PNG et un JPEG, vérifier le poids du fichier puis les dimensions avant le décodage complet, convertir en `image.NRGBA` et produire une erreur compréhensible pour un fichier invalide ou hors limites. Couvrir les cas de SPEC-09.
- [ ] **IMG-02 — Rares :** écrire une image PNG dans le chemin demandé et remonter les erreurs d’écriture. Conserver exactement les dimensions de l’entrée ; appliquer la limite de sortie distincte de la limite d’entrée.
- [ ] **IMG-03 — Rares :** implémenter `grayscale` en parcourant les pixels sans goroutines. Vérification : une petite image aux valeurs connues donne les valeurs calculées à la main.
- [ ] **IMG-04 — Rares :** implémenter `blur` sans goroutines, avec validation du rayon. Vérification : les pixels du centre, des coins et des bords respectent SPEC-02.
- [ ] **IMG-05 — Rares :** créer `cmd/local` avec les options `-in`, `-out`, `-filter`, `-radius` et `-mode sequential`. Accepter `grayscale`, `blur` et `sobel` ; préciser que `-radius` concerne uniquement le flou. Afficher une aide et rejeter un filtre inconnu ou un paramètre invalide.
- [ ] **IMG-06 — Rares :** ajouter les tests de référence : image 1×1, image uniforme, petite grille colorée et image avec transparence. Vérifier les pixels, les dimensions, l’alpha et l’absence de modification de la source.
- [ ] **IMG-07 — Rares :** ajouter deux images d’exemple réutilisables et noter les commandes permettant de générer leurs résultats.
- [ ] **IMG-08 — Rares :** préparer le plan d’intensité utilisé par Sobel à partir d’une image couleur, en réutilisant la formule de SPEC-01. Vérifier les valeurs sur une petite grille connue ; conserver séparément l’alpha de la source.
- [ ] **IMG-09 — Rares :** implémenter le calcul séquentiel des deux gradients de Sobel avec les noyaux 3×3 de SPEC-08. Vérifier les valeurs signées de `Gx` et `Gy` sur des transitions verticales et horizontales de faible contraste, puis sur leurs inverses.
- [ ] **IMG-10 — Rares :** convertir les gradients en image de contours selon SPEC-08 et brancher le filtre `sobel` dans le programme local. Vérifier l’arrondi, la saturation à 255, les dimensions et la conservation de l’alpha.
- [ ] **IMG-11 — Rares :** ajouter les tests spécifiques de Sobel : image uniforme et image 1×1 donnant des canaux RGB nuls, image 1×N et N×1, contours horizontaux/verticaux/diagonaux, coins et bords, contraste inversé et transparence. Inclure des valeurs attendues calculées à la main pour éviter de valider uniquement par comparaison entre deux implémentations.

**J1 — Validation :** les tests des trois filtres passent. Depuis `go/`, les commandes suivantes produisent les résultats attendus, y compris les contours avec Sobel :

```bash
go run ./cmd/local -in testdata/sample.png -out result.png -filter blur -radius 2 -mode sequential
go run ./cmd/local -in testdata/sample.png -out contours.png -filter sobel -mode sequential
```

## Pilier 4 — Ajouter la concurrence au calcul d’une image

**Responsable unique : Najib. Dépendances : SPEC-03 et SPEC-08 ; validation finale après J1.**

- [ ] **CONC-01 — Najib :** découper une image en bandes couvrant toutes les lignes exactement une fois. Vérifier une hauteur non divisible par le nombre de bandes et une image plus petite que le nombre de workers.
- [ ] **CONC-02 — Najib :** créer une file bornée de tâches et un pool de N workers. Une tâche contient la bande à traiter et un moyen d’indiquer sa fin à la requête concernée.
- [ ] **CONC-03 — Najib :** faire lire tous les workers dans la source immuable et écrire chacun uniquement dans sa bande de destination. Pour le flou, lire les lignes voisines jusqu’au rayon choisi ; pour Sobel, lire une ligne voisine au-dessus et au-dessous, même hors de la bande. Répliquer les pixels uniquement aux bords réels de l’image, jamais aux frontières entre bandes.
- [ ] **CONC-04 — Najib :** attendre la fin de toutes les bandes avant d’utiliser le résultat. Prévoir l’arrêt du pool et éviter qu’une notification de fin reste bloquée lorsqu’une requête est abandonnée.
- [ ] **CONC-05 — Najib :** après la livraison de `cmd/local` par Rares à J1, ajouter `-mode concurrent` et `-workers N`, en rejetant les valeurs nulles ou négatives. Najib devient responsable des modifications de ce programme pour cette étape.
- [ ] **CONC-06 — Najib :** comparer automatiquement, pixel par pixel, les sorties séquentielle et concurrente pour les trois filtres et plusieurs nombres de workers, dont 1.
- [ ] **CONC-07 — Najib :** exécuter les tests avec le détecteur de courses de Go et corriger les accès concurrents incorrects.
- [ ] **CONC-08 — Najib :** préparer complètement le plan d’intensité de Sobel avant de soumettre les bandes aux workers, puis le partager en lecture seule. Ajouter un test avec un contour traversant une frontière entre bandes et un autre situé exactement sur cette frontière ; les résultats doivent être identiques à la référence séquentielle, sans raccord visible.
- [ ] **CONC-09 — Najib :** documenter dans `go/docs/concurrence.md` l’API du pool, sa création et son arrêt, les règles de lecture/écriture des images et le comportement lors d’un abandon. Fournir à Chaima un exemple d’appel utilisable depuis le serveur ; le pilier 6 réutilise ce pool sans le réécrire.

**J2 — Validation :** les résultats sont identiques à J1 pour toutes les configurations testées et aucun accès concurrent incorrect n’est signalé.

## Pilier 5 — Relier un client et un serveur par TCP

**Responsable unique : Chaima. Dépendances : SPEC-03 à SPEC-06 et SPEC-09. Le protocole peut être testé avant que les filtres soient terminés.**

- [ ] **NET-01 — Chaima :** implémenter dans `internal/protocol` la lecture et l’écriture des requêtes et réponses. Traiter les lectures partielles : un appel à `Read` ne garantit pas la réception d’un message complet.
- [ ] **NET-02 — Chaima :** tester le protocole avec des messages transmis en plusieurs fragments, des données tronquées, un en-tête invalide et des tailles dépassant les limites. Vérifier séparément les limites d’en-tête, d’image d’entrée et d’image résultat.
- [ ] **NET-03 — Chaima :** créer `cmd/server` avec `-addr`, accepter une connexion et décoder sa requête.
- [ ] **NET-04 — Chaima :** valider la requête, appeler le traitement séquentiel de J1, encoder le résultat en PNG, l’envoyer au client et fermer la connexion.
- [ ] **NET-05 — Chaima :** créer `cmd/client` avec `-addr`, `-in`, `-out`, `-filter` et `-radius`. Permettre notamment `-filter sobel` sur une image couleur sans rayon ; transmettre le rayon uniquement pour `blur`. Envoyer le contenu de l’image, puis enregistrer le résultat reçu.
- [ ] **NET-06 — Chaima :** afficher côté client les erreurs renvoyées par le serveur ; ne pas créer un fichier résultat lorsque la réponse indique un échec.
- [ ] **NET-07 — Chaima :** ajouter un test d’intégration qui démarre le serveur sur un port disponible, envoie une petite image pour chacun des trois filtres et compare les pixels reçus à la référence séquentielle. Pour Sobel, partir d’une image couleur et vérifier également l’alpha.
- [ ] **NET-08 — Chaima :** rédiger `go/docs/reseau.md` avec les commandes du client et du serveur, leurs erreurs et leurs limites. Vérifier la conformité à `protocole.md` ; signaler à Najib toute modification nécessaire du contrat au lieu de changer le format de message unilatéralement.

**J3 — Validation :** ces commandes, dans deux terminaux ouverts dans `go/`, permettent un aller-retour complet :

```bash
# Terminal 1
go run ./cmd/server -addr 127.0.0.1:9000

# Terminal 2
go run ./cmd/client -addr 127.0.0.1:9000 -in testdata/sample.png -out remote.png -filter blur -radius 2
go run ./cmd/client -addr 127.0.0.1:9000 -in testdata/sample.png -out remote-contours.png -filter sobel
```

## Pilier 6 — Intégrer le serveur multi-client et le pool partagé

**Responsable unique : Chaima. Dépendances : J2, J3 et CONC-09.**

- [ ] **SRV-01 — Chaima :** confier chaque connexion acceptée à une goroutine, avec des variables et des images propres à cette connexion. Une erreur client doit rester locale à cette requête.
- [ ] **SRV-02 — Chaima :** créer au démarrage du serveur une seule instance du pool livré au pilier 4 et appeler son API pour les différentes requêtes. Gérer sa durée de vie côté serveur ; les changements internes au pool restent des corrections du pilier 4, à confier à Najib.
- [ ] **SRV-03 — Chaima :** ajouter les options `-workers` et `-max-clients`, appliquer les limites définies en SPEC-06 et renvoyer une erreur compréhensible lorsque le serveur est à capacité.
- [ ] **SRV-04 — Chaima :** appliquer des délais de lecture/écriture, fermer les connexions sur tous les chemins de sortie et renvoyer une erreur exploitable pour les requêtes refusées.
- [ ] **SRV-05 — Chaima :** vérifier qu’un client lent ou déconnecté ne bloque pas durablement le pool ni les autres clients. Utiliser le comportement d’abandon documenté en CONC-09 et signaler à Najib les défauts du pool avec un cas reproductible.
- [ ] **SRV-06 — Chaima :** ajouter un test avec au moins 5 clients simultanés, en configurant `-max-clients` à au moins 5, utilisant des images ou filtres différents, dont au moins une requête pour chacun des trois filtres. Vérifier les résultats, puis tester séparément la saturation avec la limite par défaut de 4 clients.
- [ ] **SRV-07 — Chaima :** répéter les tests multi-clients et les scénarios d’erreur avec le détecteur de courses ; corriger les blocages et fuites du serveur, et transmettre à Najib les défauts relevant du pool.
- [ ] **SRV-08 — Chaima :** mettre à jour `go/docs/reseau.md` avec l’intégration du pool, la limite de clients et les délais ; fournir à Najib les commandes permettant de lancer le serveur pour ses mesures de charge.

**J4 — Validation :** le serveur traite simultanément plusieurs clients, le nombre de workers reste borné et les résultats restent conformes à J1.

## Pilier 7 — Mesurer et expliquer les performances

**Responsable unique : Najib. Dépendances : J2 pour le calcul ; J4 et SRV-08 pour le réseau. Najib prépare lui-même le jeu de mesure et les outils de charge en utilisant les programmes livrés.**

- [ ] **PERF-01 — Najib :** constituer un jeu reproductible d’images de différentes tailles, par exemple 256×256, 1024×1024 et 2048×2048. Noter leur provenance ou leur méthode de génération.
- [ ] **PERF-02 — Najib :** écrire des benchmarks Go pour mesurer uniquement le calcul, sans lecture de fichier, décodage, encodage ni réseau. Couvrir `grayscale`, `blur` et `sobel`, avec les mêmes images et paramètres dans les deux modes. Pour Sobel, inclure la préparation du plan d’intensité dans les deux mesures ; le rayon ne concerne que le flou.
- [ ] **PERF-03 — Najib :** mesurer le séquentiel et le concurrent avec 1, 2, 4 et 8 workers. Répéter les mesures au moins 5 fois et noter le processeur, le nombre de cœurs, la version de Go et les paramètres.
- [ ] **PERF-04 — Najib :** préparer un outil ou un script de charge et mesurer séparément le temps total vu par le client et le débit, en images par seconde, avec 1, 2 et 5 clients simultanés. Configurer une capacité d’au moins 5 clients pour ces comparaisons ; mesurer séparément la saturation avec une limite de 4 clients.
- [ ] **PERF-05 — Najib :** rédiger `go/docs/performances.md` avec les résultats, leur variabilité et l’accélération `temps séquentiel / temps concurrent`.
- [ ] **PERF-06 — Najib :** expliquer les gains et les limites observés : coût des goroutines sur les petites images, influence du rayon, nombre de cœurs, encodage et réseau. Un résultat plus lent doit être expliqué, pas masqué.

Tableau à remplir pour le calcul seul :

| Image | Filtre / rayon | Mode | Workers | Temps médian | Accélération |
|---|---|---|---|---|---|
| … | … | Séquentiel | — | … | 1 |
| … | … | Concurrent | … | … | … |

## Pilier 8 — Vérifier et préparer le rendu

**Responsable unique : Rares. Dépendances : J4 et mesures terminées. Chaque propriétaire livre au préalable ses tests et sa documentation.**

- [ ] **FIN-01 — Rares :** rédiger le README avec les prérequis, les commandes d’installation et d’exécution, les trois filtres, leurs paramètres, les tailles acceptées et les exemples d’erreur.
- [ ] **FIN-02 — Rares :** intégrer au dossier final une présentation de l’architecture à partir de `specifications.md`, `concurrence.md` et `reseau.md`, puis vérifier sa cohérence avec les programmes livrés.
- [ ] **FIN-03 — Rares :** vérifier que la documentation du protocole, les limites et les exemples correspondent à l’application. Faire corriger les écarts par le propriétaire du pilier concerné avant de finaliser le rendu.
- [ ] **FIN-04 — Rares :** depuis `go/`, exécuter les vérifications ci-dessous, y compris les tests réseau, et conserver leur résultat. Affecter chaque correction à son propriétaire puis relancer les vérifications concernées.
- [ ] **FIN-05 — Rares :** vérifier le projet depuis un nouveau clone en suivant uniquement le README, puis faire relire cette procédure par Najib ou Chaima et traiter les retours.
- [ ] **FIN-06 — Rares :** préparer les fichiers et commandes de démonstration : image originale, trois filtres dont Sobel, comparaison séquentiel/concurrent, plusieurs clients et une erreur correctement gérée.
- [ ] **FIN-07 — Rares :** organiser une revue où chacun explique sa partie et le fonctionnement global ; vérifier que le code produit avec l’IA est compris. Le cours demande de pouvoir expliquer le code livré.
- [ ] **FIN-08 — Rares :** vérifier les fichiers demandés pour le rendu, intégrer les dernières contributions validées et pousser les commits avant l’échéance confirmée.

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
| Démarrage | Pilier 1 : dépôt, installation et organisation | Pilier 2 : spécifications et interfaces | Installer son environnement ; préparer les scénarios de tests du pilier 5 à partir des spécifications en cours |
| Après publication des interfaces | Pilier 3 : filtres séquentiels et tests | Pilier 4 : découpage et pool avec des tâches de test | Pilier 5 : protocole et réseau avec un traitement de test |
| Après J1 | Corrections du pilier 3 ; préparer le README et la démonstration du pilier 8 | Intégrer le calcul concurrent → J2 ; commencer les mesures locales | Intégrer le calcul séquentiel au réseau → J3 |
| Après J2 et J3 | Préparer la documentation et les vérifications de livraison | Pilier 7 : benchmarks locaux et outil de charge | Pilier 6 : intégrer le pool livré, tester les clients simultanés → J4 |
| Après J4 | Pilier 8 : vérification finale et rendu → J5 | Finir les mesures réseau et leur analyse | Corriger les défauts réseau identifiés et finaliser sa documentation |

### Propriété des fichiers et passages de relais

| Partie | Propriétaire / règle |
|---|---|
| `internal/filters/`, lecture/écriture des images, tests de référence | Rares ; Najib utilise les fonctions publiques pour la concurrence |
| `internal/processing/`, tests du pool | Najib ; Chaima instancie et appelle le pool depuis le serveur |
| `internal/protocol/`, `cmd/client/`, `cmd/server/`, tests réseau | Chaima pendant les piliers 5 et 6 |
| `cmd/local/` | Rares jusqu’à J1, puis passage explicite à Najib pour CONC-05 ; pas de modification simultanée |
| `docs/specifications.md`, `docs/protocole.md` | Najib définit et maintient les contrats ; les autres lui signalent les changements nécessaires |
| `docs/concurrence.md`, `docs/performances.md`, benchmarks et outils de charge | Najib |
| `docs/reseau.md` | Chaima |
| README, dossier de démonstration et assemblage du rendu | Rares |

Ces chemins sont relatifs à `go/`. Un défaut trouvé dans un autre module donne lieu à une issue avec un exemple reproductible ; son propriétaire réalise la correction. Les relectures ne modifient pas cette répartition.

Les jalons se valident dans l’ordre **J1 → J2/J3 → J4 → J5**. J2 et J3 peuvent avancer en parallèle. Pour le calcul séquentiel, l’ordre conseillé est `grayscale → blur → sobel`. Les trois filtres font partie du périmètre principal ; ajoutez d’autres filtres seulement après avoir obtenu le service complet et ses mesures.

## Bonus facultatifs, après J5

Les bonus sont hors de l’équilibrage des piliers obligatoires. Ils restent attribués à une seule personne chacun.

- [ ] **BONUS-01 — Rares :** ajouter un seuil configurable après Sobel pour produire une image de contours binaires, avec une définition précise du seuil et les tests correspondants ; faire documenter l’évolution du contrat par Najib avant intégration.
- [ ] **BONUS-02 — Najib :** préparer la définition et l’orchestration d’une chaîne de filtres. Toute extension du protocole réseau est ensuite une évolution séparée du pilier de Chaima, à planifier avant activation côté client.
- [ ] **BONUS-03 — Chaima :** automatiser les tests et la compilation à chaque proposition de modification sur GitHub.

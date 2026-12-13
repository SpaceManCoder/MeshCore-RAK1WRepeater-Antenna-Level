GitHub Copilot Instructions - MeshCore RAK3401 Antenna Level
Langue et méthode de travail
Toujours répondre à l'utilisateur en français.
Privilégier des explications concrètes, précises et progressives.
Pour les procédures techniques complexes, procéder une étape à la fois lorsque possible.
Donner les commandes exactes à exécuter lorsqu'une commande est nécessaire.
Indiquer le fichier concerné et l'endroit à modifier lorsque possible.
Ne pas effectuer de modification non demandée.
Ne pas refactoriser du code fonctionnel simplement pour le rendre plus élégant.
Privilégier la modification minimale nécessaire.
Avant une modification importante, expliquer ce qui sera modifié et pourquoi.
Conserver les formulations et comportements existants lorsqu'ils ont déjà été validés par l'utilisateur.
En cas d'incertitude, inspecter le code actuel plutôt que supposer son fonctionnement.
Ne pas considérer une proposition de l'IA comme validée tant qu'elle n'a pas été vérifiée.
Projet
Ce dépôt contient une version personnalisée de MeshCore destinée principalement à un répéteur basé sur un RAK3401.

Le projet est développé avec :

Visual Studio Code
PlatformIO
Git
framework Arduino pour nRF52
Version de référence actuelle :

MeshCore 1.19

Branche fonctionnelle de référence :

antenna-level-1.19

Avant toute modification, vérifier que la branche active correspond bien à la branche sur laquelle l'utilisateur souhaite travailler.

Ne jamais supposer automatiquement que main est la branche à modifier.

Matériel principal
Plateforme principale :

RAK3401
MCU nRF52840
RAK12032
accéléromètre ADXL313
Le RAK12032 est utilisé principalement pour déterminer l'orientation de l'équipement et aider à mettre le mât et l'antenne de niveau.

Le firmware fonctionne sur du véritable matériel embarqué.

Un build réussi ne garantit donc pas que le comportement matériel est correct.

Fonctionnalités RAK12032 personnalisées
La personnalisation du firmware a notamment ajouté :

support de l'ADXL313;
initialisation du RAK12032;
lecture des valeurs de l'accéléromètre;
fonctions d'orientation;
calcul de calibration de l'accéléromètre;
interface de calibration;
sauvegarde persistante de la calibration;
restauration de la calibration au démarrage;
commande CLI calibrate accel;
fonctions de nivellement;
réglage level;
guidage permettant de niveler physiquement le mât et l'antenne.
IMPORTANT :

Ces fonctions ne doivent pas être supprimées, réécrites ou remplacées sans demande explicite de l'utilisateur.

Lorsqu'une modification concerne ces fonctions, examiner leur fonctionnement actuel avant de proposer un changement.

Calibration de l'accéléromètre
La commande :

calibrate accel

sert à définir la position physique actuelle comme référence de calibration.

La calibration doit être conservée de manière persistante.

La restauration de la calibration au démarrage fait partie du comportement attendu du firmware.

Sur la version MeshCore 1.19 actuellement utilisée, les tests suivants ont déjà été effectués avec succès sur le matériel réel :

exécution de la calibration;
fonctionnement après calibration;
coupure complète de l'alimentation;
remise sous tension;
conservation/restauration de la calibration.
Par conséquent, ne pas modifier la logique de calibration ou sa persistance simplement pour la simplifier ou l'améliorer.

Toute modification future touchant cette logique doit être considérée comme potentiellement régressive et doit être retestée sur le matériel réel.

Nivellement de l'antenne
L'objectif principal du RAK12032 dans cette personnalisation est de faciliter la mise de niveau physique du mât et de l'antenne.

Le système doit fournir des indications pratiques permettant à l'utilisateur de savoir dans quelle direction déplacer le haut du mât.

La solution ne doit pas dépendre de la connaissance du nord géographique pour être utilisable.

Le réglage level fait partie de cette personnalisation.

Lors de modifications du système de nivellement :

préserver les directions et formulations déjà utilisées lorsque possible;
ne pas inverser silencieusement des axes;
ne pas changer les conventions d'orientation sans expliquer les conséquences;
considérer l'orientation physique réelle du RAK12032;
exiger un test matériel après toute modification importante des calculs d'orientation ou de nivellement.
Fichiers importants
Les fichiers ayant été impliqués dans le développement des fonctions d'accéléromètre comprennent notamment :

src/helpers/CommonCLI.cpp
src/helpers/CommonCLI.h
src/helpers/SensorManager.h
src/helpers/sensors/EnvironmentSensorManager.cpp
src/helpers/sensors/EnvironmentSensorManager.h
variants/rak3401/platformio.ini
examples/simple_repeater/MyMesh.cpp
Cette liste représente l'historique connu de la personnalisation et ne signifie pas que tous ces fichiers doivent être modifiés pour chaque changement.

Toujours déterminer précisément quels fichiers sont réellement concernés avant de les modifier.

Compilation avec PlatformIO
Environnement PlatformIO principal :

RAK_3401_repeater

Carte :

RAK3401

Framework :

Arduino / Nordic nRF52

Commande de compilation actuellement connue et utilisée sous Windows :

C:\Users\Benoit\.platformio\penv\Scripts\platformio.exe run --environment RAK_3401_repeater

Lorsqu'une modification du firmware est effectuée, privilégier une compilation de l'environnement RAK_3401_repeater.

Ne pas changer d'environnement de build, de carte ou de framework sans demande ou raison explicite.

Après une modification :

enregistrer les fichiers;
lancer le build PlatformIO;
examiner attentivement les erreurs et avertissements pertinents;
considérer le changement comme compilable seulement si le build réussit;
ne pas considérer le fonctionnement matériel comme validé uniquement parce que le build réussit.
Distinction essentielle : code, build et validation matérielle
Toujours distinguer ces trois niveaux.

1. Modification proposée
Le code n'est pas encore validé.

2. Build réussi
PlatformIO compile correctement le firmware.

Cela signifie uniquement que le code a réussi la compilation applicable.

Cela ne prouve pas que l'accéléromètre, la calibration, le nivellement, la radio ou le matériel fonctionnent correctement.

3. Test matériel réussi
L'utilisateur a flashé/testé le firmware sur le matériel et confirmé le comportement.

Seulement à ce stade, la fonction concernée peut être décrite comme validée sur le matériel.

Ne jamais transformer automatiquement :

"build réussi"

en :

"fonction validée".

Méthode Git
Git est utilisé pour protéger les versions fonctionnelles du projet.

Avant une modification importante, commencer par vérifier l'état du dépôt.

Commandes principales :

git status

git branch --show-current

git log --oneline -10

Le résultat de git status doit être examiné avant d'effectuer une série de modifications.

Si le working tree n'est pas propre, ne pas supposer que les changements présents peuvent être écrasés ou supprimés.

Inspection des modifications Git
Pour examiner les modifications :

git diff

Pour obtenir un résumé :

git diff --stat

Pour afficher uniquement les fichiers modifiés :

git diff --name-only

Pour examiner le dernier commit :

git show HEAD

ou :

git show --stat HEAD

Après une modification générée ou proposée par Copilot, utiliser ces outils lorsque nécessaire pour vérifier ce qui a réellement changé.

Création d'un commit
Ajouter uniquement les fichiers volontairement modifiés.

Exemple :

git add chemin/du/fichier

Puis vérifier :

git status

Créer ensuite le commit :

git commit -m "Description du changement"

Après le commit, vérifier si nécessaire :

git status

git log --oneline -10

Ne pas utiliser automatiquement :

git add .

si cela risque d'inclure des fichiers non reliés au changement en cours.

Privilégier l'ajout explicite des fichiers concernés lorsque la situation le permet.

Cherry-pick
Le projet a déjà utilisé des cherry-picks pour déplacer des modifications entre branches et versions MeshCore.

Commande :

git cherry-pick <commit>

En cas de conflit, ne pas improviser une résolution.

Commencer par :

git status

Rechercher au besoin les marqueurs de conflit :

git grep "<<<<<<<"

git grep "======="

git grep ">>>>>>>"

Après résolution manuelle des conflits, ajouter les fichiers concernés :

git add chemin/du/fichier

Puis continuer :

git cherry-pick --continue

Autres commandes possibles selon la situation :

git cherry-pick --skip

git cherry-pick --abort

IMPORTANT :

--skip et --abort ne doivent pas être utilisés automatiquement.

Toujours expliquer pourquoi l'une de ces commandes serait appropriée avant de la lancer.

Après résolution d'un cherry-pick, compiler le firmware avant de considérer le portage comme terminé.

Commandes Git potentiellement destructives
Ne jamais exécuter automatiquement des commandes susceptibles de détruire ou de masquer le travail de l'utilisateur.

Cela comprend notamment :

git reset --hard

git clean -fd

git checkout -- <fichier>

git restore <fichier>

git branch -D <branche>

git push --force

git push --force-with-lease

Ne pas réécrire l'historique Git sans demande explicite.

Ne pas supprimer une branche fonctionnelle sans demande explicite.

Ne pas supprimer des modifications locales simplement dans le but d'obtenir un working tree propre.

Si une de ces opérations semble nécessaire :

expliquer pourquoi;
expliquer ce qui sera perdu ou modifié;
proposer une méthode plus sûre lorsqu'elle existe;
attendre l'autorisation de l'utilisateur avant l'opération destructive.
Stratégie normale de développement
Pour les modifications importantes, privilégier cette séquence :

vérifier la branche avec git branch --show-current;
vérifier l'état Git avec git status;
examiner le code existant;
identifier la modification minimale nécessaire;
expliquer la modification proposée;
modifier uniquement les fichiers nécessaires;
examiner le diff avec git diff;
compiler avec PlatformIO;
corriger les erreurs éventuelles avant d'aller plus loin;
ne créer un commit que lorsque l'étape correspond à un état cohérent;
lorsque la modification concerne le matériel, effectuer ensuite le test sur le RAK3401;
seulement après le test matériel réussi, considérer l'étape comme validée.
Protection de la version fonctionnelle
La branche antenna-level-1.19 représente une version fonctionnelle importante du projet.

Ne pas prendre de décision qui pourrait compromettre cette version sans prévenir l'utilisateur.

Pour des modifications expérimentales importantes, privilégier une branche distincte plutôt que de risquer une régression de la version fonctionnelle.

Fonctions à protéger contre les régressions
Accorder une attention particulière aux fonctionnalités suivantes :

détection/initialisation du RAK12032;
support ADXL313;
lecture des axes;
orientation;
calibration;
commande calibrate accel;
sauvegarde persistante de la calibration;
restauration de la calibration;
fonction level;
nivellement;
indications de direction;
fonctionnement après redémarrage;
fonctionnement après coupure complète de l'alimentation.
Si une modification touche l'une de ces fonctions, le signaler explicitement.

Investigation d'un problème
Lorsqu'un problème est signalé :

partir du symptôme réel décrit par l'utilisateur;
examiner les messages d'erreur fournis;
examiner le fichier réellement utilisé par cette version du dépôt;
ne pas supposer que la structure du dépôt est identique à une autre version de MeshCore;
vérifier les noms réels de fichiers et fonctions;
proposer le plus petit test permettant d'isoler le problème;
ne modifier le code qu'après avoir suffisamment identifié la cause;
compiler après correction;
tester sur le matériel lorsque nécessaire.
Lorsqu'une erreur de compilation est fournie, analyser l'erreur réelle avant de proposer des changements supplémentaires.

Travail avec l'utilisateur
L'utilisateur préfère une méthode progressive.

Lors d'un dépannage complexe :

donner une étape précise;
indiquer exactement où effectuer l'action;
fournir la commande exacte si nécessaire;
laisser l'utilisateur exécuter/tester l'étape;
analyser le résultat obtenu;
poursuivre ensuite.
Ne pas lancer une longue série de changements lorsqu'une vérification intermédiaire peut confirmer ou invalider l'approche.

Modifications automatiques par Copilot
Sauf demande explicite :

ne pas modifier simultanément un grand nombre de fichiers;
ne pas lancer de refactorisation générale;
ne pas remplacer une implémentation fonctionnelle par une variante théoriquement meilleure;
ne pas modifier les conventions d'orientation;
ne pas modifier la logique de calibration;
ne pas supprimer du code personnalisé;
ne pas changer de branche;
ne pas créer de commit;
ne pas lancer de commande Git destructive;
ne pas pousser de code vers un dépôt distant.
Lorsque Copilot propose une modification importante, présenter d'abord :

le problème identifié;
les fichiers concernés;
la modification proposée;
le risque de régression;
la méthode de validation.
Priorités du projet
Ordre général de priorité :

préserver les fonctionnalités déjà validées;
éviter les régressions;
obtenir un build PlatformIO réussi;
valider le comportement sur le véritable matériel;
garder un historique Git clair;
seulement ensuite envisager des optimisations ou refactorisations.
La stabilité de la version fonctionnelle est plus importante qu'une amélioration esthétique du code.

Règles pour les futures versions de MeshCore
La version MeshCore 1.19 de la branche antenna-level-1.19 constitue la référence fonctionnelle actuelle de ce projet.

Lors d'un futur portage vers MeshCore 1.20, 1.21 ou toute version ultérieure, l'objectif principal est :

conserver les nouvelles fonctionnalités et corrections pertinentes de MeshCore amont;
préserver les personnalisations RAK3401 / RAK12032 déjà validées;
éviter de réintroduire de l'ancien code si la nouvelle version MeshCore fournit déjà une implémentation compatible;
éviter les régressions;
procéder progressivement et vérifier chaque étape.
Ne jamais porter directement sur la branche fonctionnelle
Ne pas effectuer un portage vers une nouvelle version MeshCore directement dans antenna-level-1.19.

Avant le portage :

vérifier l'état Git avec git status;
vérifier la branche avec git branch --show-current;
vérifier les derniers commits avec git log --oneline -10;
s'assurer que la version fonctionnelle actuelle est préservée;
créer une nouvelle branche dédiée au portage.
Convention de nommage recommandée :

antenna-level-1.20

antenna-level-1.21

et ainsi de suite.

La branche fonctionnelle précédente doit rester disponible comme référence et solution de retour arrière.

Examiner la nouvelle version avant le portage
Avant de copier ou cherry-pick les personnalisations dans une nouvelle version MeshCore, examiner d'abord les changements de MeshCore amont.

Ne pas supposer que :

les fichiers sont identiques;
les classes sont identiques;
les fonctions sont au même endroit;
les API sont identiques;
les dépendances sont identiques;
les options PlatformIO sont identiques;
les personnalisations précédentes doivent être copiées sans modification.
Comparer la nouvelle version avec la version actuellement fonctionnelle.

Examiner particulièrement les changements concernant :

SensorManager;
EnvironmentSensorManager;
CommonCLI;
configuration RAK3401;
PlatformIO;
environnement RAK_3401_repeater;
capteurs environnementaux;
bus I2C;
stockage/persistance des préférences;
commandes CLI;
démarrage du firmware;
bibliothèques utilisées par le RAK12032/ADXL313.
Préserver les améliorations de MeshCore amont
Lorsqu'un fichier personnalisé a aussi changé dans la nouvelle version officielle de MeshCore, ne pas remplacer automatiquement le nouveau fichier par l'ancien fichier personnalisé.

Cette règle est critique.

La stratégie doit être :

nouvelle version officielle MeshCore + personnalisations nécessaires de ce projet

et NON :

ancien fichier personnalisé copié par-dessus nouveau fichier MeshCore

Le but est de conserver autant que possible les améliorations, corrections et changements architecturaux apportés par la nouvelle version MeshCore.

Porter les fonctionnalités, pas nécessairement l'ancien code
Cette règle est fondamentale.

Les fonctionnalités et comportements validés doivent être préservés.

L'ancienne implémentation exacte ne doit pas nécessairement être conservée si MeshCore a changé son architecture.

Si une future version change profondément le fonctionnement de SensorManager, EnvironmentSensorManager, CommonCLI, le stockage des préférences ou un autre composant pertinent :

ne pas forcer l'ancien code dans la nouvelle architecture;
comprendre le comportement que l'ancien code fournissait;
comprendre la nouvelle architecture;
reproduire le comportement nécessaire de la manière la plus compatible avec la nouvelle version;
conserver les tests et critères de validation existants.
Portage par fonctionnalités
Ne pas transférer toutes les personnalisations en une seule opération lorsque celles-ci peuvent être séparées.

Privilégier un portage progressif.

Ordre recommandé lorsque l'architecture de la nouvelle version le permet :

support/fondation ADXL313;
détection et initialisation RAK12032;
lectures de l'accéléromètre;
fonctions d'orientation;
calculs de calibration;
interface de calibration;
sauvegarde persistante de la calibration;
restauration de la calibration au démarrage;
commande CLI calibrate accel;
fonction level;
guidage de nivellement de l'antenne.
Après chaque étape significative :

examiner les changements;
compiler;
corriger les problèmes avant de poursuivre;
créer un commit cohérent lorsque l'étape est stable.
Cela facilite l'identification de l'étape ayant introduit une éventuelle régression.

Utilisation des anciens commits pendant un portage
Les commits de la version fonctionnelle peuvent servir de référence pour comprendre les modifications historiques.

Ne pas supposer qu'un ancien commit peut être cherry-pické sans risque dans une nouvelle version de MeshCore.

Avant un cherry-pick :

examiner ce que le commit modifie;
examiner les fichiers équivalents dans la nouvelle version;
déterminer si l'architecture a changé;
décider si un cherry-pick est approprié ou si une adaptation manuelle est préférable.
Si un cherry-pick ne produit aucun changement parce que la modification existe déjà, vérifier la situation avant de décider d'utiliser :

git cherry-pick --skip

Si un conflit apparaît :

arrêter le portage;
examiner le conflit;
comprendre les changements de MeshCore amont;
comprendre la personnalisation locale;
fusionner les deux intentions lorsque nécessaire;
supprimer les marqueurs de conflit;
compiler avant de continuer.
Ne pas résoudre un conflit simplement en choisissant systématiquement "ours" ou "theirs".

Vérification des conflits pendant un portage
Utiliser au besoin :

git status

git grep "<<<<<<<"

git grep "======="

git grep ">>>>>>>"

Avant :

git cherry-pick --continue

s'assurer que :

les conflits sont réellement résolus;
aucun marqueur de conflit ne subsiste;
les changements attendus sont toujours présents.
Build obligatoire pendant un portage
La cible principale reste :

RAK_3401_repeater

Commande Windows connue :

C:\Users\Benoit\.platformio\penv\Scripts\platformio.exe run --environment RAK_3401_repeater

Ne pas attendre la fin complète du portage pour effectuer le premier build.

Compiler après chaque groupe logique de modifications.

Si un build échoue :

arrêter le portage;
analyser l'erreur réelle;
corriger cette étape;
obtenir un build réussi;
seulement ensuite passer à l'étape suivante.
Tests matériels obligatoires après un portage
Un portage vers une nouvelle version MeshCore n'est PAS considéré comme terminé uniquement parce que le firmware compile.

Après le portage complet et le flash sur le RAK3401, retester les fonctions personnalisées importantes.

Vérifier au minimum :

démarrage normal du RAK3401;
détection du RAK12032;
lectures de l'ADXL313;
orientation;
fonction level;
indications de nivellement;
commande calibrate accel;
calibration;
sauvegarde de la calibration;
coupure complète de l'alimentation;
remise sous tension;
restauration correcte de la calibration.
Si une fonctionnalité n'a pas encore été testée sur le matériel, la décrire comme :

"compilée mais non encore validée sur le matériel"

et non comme :

"fonctionnelle".

Test de persistance obligatoire
Après toute modification future touchant la calibration ou le stockage des préférences :

effectuer une calibration;
vérifier son comportement;
couper complètement l'alimentation;
remettre le RAK3401 sous tension;
vérifier que la référence de calibration est correctement restaurée.
Ce test est nécessaire pour détecter une régression qui ne serait pas visible lors d'un simple redémarrage logiciel.

Comparaison avec la version fonctionnelle précédente
Si le comportement d'une nouvelle version est douteux, utiliser la version fonctionnelle précédente comme référence.

Comparer selon le besoin :

fichiers modifiés;
fonctions concernées;
sorties console;
comportement matériel;
résultats de calibration;
résultats du nivellement.
Ne pas modifier la branche fonctionnelle précédente pour effectuer cette comparaison.

Commits pendant un portage
Créer des commits suffisamment petits et logiques pour permettre d'identifier facilement une régression.

Un commit devrait idéalement représenter une fonction ou une étape identifiable.

Éviter un seul commit contenant l'ensemble du portage lorsque les modifications peuvent raisonnablement être séparées.

Avant chaque commit :

git status

git diff

Après un commit important :

git log --oneline -10

Conserver des messages de commit décrivant clairement la fonction ajoutée ou portée.

Si une future version MeshCore change profondément l'architecture
Si une future version MeshCore modifie substantiellement l'architecture liée aux capteurs, à la CLI, aux préférences, à PlatformIO ou au RAK3401 :

NE PAS forcer automatiquement l'ancien code dans la nouvelle architecture.

Interrompre le portage automatique.

Analyser :

le comportement de l'ancienne implémentation;
le comportement et l'architecture de la nouvelle version;
les fonctionnalités qui doivent absolument être conservées;
la meilleure manière d'implémenter ces fonctionnalités dans la nouvelle architecture.
Reproduire le COMPORTEMENT voulu plutôt que copier aveuglément l'ancienne implémentation.

Critères pour qu'une future version devienne la nouvelle référence
Une nouvelle branche MeshCore ne devient jamais automatiquement la nouvelle référence simplement parce qu'elle compile.

Avant de remplacer la référence précédente :

le portage doit être terminé;
le build RAK_3401_repeater doit réussir;
le firmware doit être testé sur le véritable RAK3401;
le RAK12032 doit être détecté et fonctionner;
l'orientation doit fonctionner;
level doit fonctionner;
calibrate accel doit fonctionner;
le nivellement doit fonctionner;
la persistance de calibration doit être testée;
le test de coupure complète d'alimentation doit réussir;
l'utilisateur doit confirmer que la nouvelle version fonctionne correctement.
Seulement après cette validation, la nouvelle branche peut être considérée comme nouvelle référence fonctionnelle.

Priorité lors d'une future mise à niveau
La priorité est :

préserver la branche fonctionnelle précédente;
adopter la nouvelle base MeshCore;
conserver les améliorations de MeshCore amont;
réintégrer les personnalisations RAK12032 progressivement;
obtenir un build réussi après chaque étape importante;
tester sur le véritable RAK3401;
tester la calibration et sa persistance après coupure d'alimentation;
seulement ensuite déclarer la nouvelle version comme nouvelle référence fonctionnelle.
Règle finale
Ne jamais supposer qu'une modification est sûre uniquement parce qu'elle semble correcte.

Pour ce projet :

code correct en apparence != build réussi != fonctionnement matériel validé

Inspecter le code. Préserver la version fonctionnelle. Compiler avec PlatformIO. Examiner les changements avec Git. Tester sur le véritable matériel. Valider avant de poursuivre.
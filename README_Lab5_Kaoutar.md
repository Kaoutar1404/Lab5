# LAB 5 — Analyse par rétro-ingénierie : UnCrackable Level 2

## Objectifs pédagogiques

Ce travail pratique consiste à démystifier les mécanismes de protection d'une application Android intégrant une couche native. Les compétences visées sont les suivantes :

- Identifier l'instruction `System.loadLibrary` dans le code Java décompilé
- Comprendre la liaison entre une méthode déclarée `native` en Java et son implémentation dans un fichier `.so`
- Extraire manuellement la bibliothèque partagée depuis l'archive APK
- Créer un projet Ghidra et y importer le binaire ELF
- Naviguer dans le Symbol Tree pour atteindre la fonction JNI cible
- Lire le pseudo-code C généré par le décompilateur et identifier `strncmp`
- Reconstruire la chaîne secrète à partir des octets observés
- Confirmer le résultat en saisissant le secret dans l'application

---

## Étape 1 — Prise en main de l'application

L'APK `UnCrackable-Level2.apk` est déployé sur un émulateur Android. L'interface présente un champ texte et un bouton **VERIFY**. Toute tentative avec une valeur arbitraire retourne un refus immédiat :

![Saisie incorrecte rejetée par l'application](testdeCle.png)

---

## Étape 2 — Décompilation de l'APK avec JADX

L'APK est chargé dans JADX-GUI. Le panneau de gauche expose l'arborescence complète du projet. On repère immédiatement le package `sg.vantagepoint.uncrackable2`, qui contient les classes `CodeCheck` et `MainActivity`.

En examinant `MainActivity`, on observe à la ligne 21 le chargement explicite de la bibliothèque native :

```java
System.loadLibrary("foo");
```

L'instance `m` de type `CodeCheck` est utilisée pour déléguer la vérification de la chaîne saisie par l'utilisateur.

![Code source de MainActivity dans JADX](mainActivit.jpeg)

---

## Étape 3 — Repérage de la bibliothèque libfoo.so

Dans la section **Resources > lib** de l'APK, la bibliothèque `libfoo.so` est présente pour les architectures `arm64-v8a`, `armeabi-v7a` et `x86`. En sélectionnant le fichier dans JADX, la vue hexadécimale confirme qu'il s'agit d'un binaire ELF valide (magic bytes `7F 45 4C 46`).

![Vue hexadécimale de libfoo.so dans JADX](Libraire.jpeg)

Le fichier est exporté sur le disque via un clic droit pour être ensuite analysé dans Ghidra.

---

## Étape 4 — Ouverture de Ghidra et import du binaire

La version employée est **Ghidra 12.0.4 PUBLIC** (build 2026-Mar-03, Java 25.0.2).

![Écran de démarrage de Ghidra](ghidra.png)

Un nouveau projet nommé `testk` est créé. Le fichier `libfooo.so` exporté y est importé via **File > Import File**. Ghidra reconnaît le format ELF AArch64 et propose l'analyse automatique.

![Projet testk avec libfooo.so importé](ghidraImport.jpeg)

---

## Étape 5 — Analyse statique avec le CodeBrowser

Une fois le fichier ouvert dans le **CodeBrowser**, la fenêtre **Analysis Options** apparaît. Les options par défaut sont conservées (AARCH64 ELF PLT Thunks, ASCII Strings, Demangler GNU, etc.) puis le bouton **Analyze** est cliqué pour lancer l'analyse complète.

![Options d'analyse Ghidra avant démarrage](analyseghidra.jpeg)

---

## Étape 6 — Localisation de la fonction JNI et lecture du décompilateur

Dans le **Symbol Tree**, sous `Functions`, deux fonctions JNI sont listées :

- `Java_sg_vantagepoint_uncrackable2_CodeCheck_bar`
- `Java_sg_vantagepoint_uncrackable2_CodeCheck_...`

On ouvre la première. Le décompilateur affiche le pseudo-code C reconstruit. Les lignes clés sont les suivantes :

```c
builtin_strncpy(local_50, "Thanks for all the fish", 0x18);
...
if ((iVar2 == 0x17) && (iVar2 = strncmp(__s1, local_50, 0x17), iVar2 == 0))
    uVar3 = 1;
```

La chaîne `"Thanks for all the fish"` est copiée dans un buffer local, puis comparée avec l'entrée utilisateur via `strncmp` sur 23 caractères (`0x17`). Si les deux correspondent, la fonction retourne `true`.

![Décompilateur Ghidra montrant strncmp et la chaîne secrète](decompile.jpeg)

La vue assembleur (panneau gauche) confirme l'appel à `strncmp` à l'adresse `00100e5c`.

![Vue assembleur et décompilateur côte à côte](TrouverCle.jpeg)

---

## Étape 7 — Validation du secret dans l'application

La chaîne découverte est saisie directement dans le champ de l'application, puis **VERIFY** est pressé. L'application affiche :

> **Success! This is the correct secret.**

![Validation réussie dans l'application](SuccesCle.png)

---

## Récapitulatif technique

| Étape | Action | Outil |
|---|---|---|
| Décompilation Java | Lecture du bytecode DEX | JADX-GUI |
| Extraction `.so` | Export manuel depuis l'APK | JADX-GUI |
| Import du binaire | Création projet + import ELF | Ghidra 12.0.4 |
| Analyse automatique | Désassemblage + décompilation | Ghidra CodeBrowser |
| Identification du secret | Lecture du pseudo-code C | Ghidra Decompiler |
| Validation | Saisie et vérification | Émulateur Android |

---

## Secret retrouvé

```
Thanks for all the fish
```

---

## Conclusion

L'analyse de `UnCrackable Level 2` illustre que l'externalisation de la logique de vérification vers une bibliothèque native ne constitue pas une protection suffisante. Le décompilateur de Ghidra restitue fidèlement le flux logique du code ARM64, rendant visible la chaîne de comparaison sans nécessiter aucune exécution du binaire. Une protection plus robuste exigerait a minima l'obfuscation des constantes et un chiffrement de la clé stockée en mémoire.

# Tâche 3 : tests de sécurité automatisés avec Semgrep

| Nom complet | Identifiant GitHub |
|---|---|
| Brice Bakoup Wafo | KingBrick12 |

J'ai gardé le même cas d'étude que pour la tâche 2 : le module **`tika-parser-ocr-module`** d'Apache Tika.

**En bref :**
- le CI échoue dès qu'un commit ajoute une vulnérabilité détectée par Semgrep ;
- j'ai introduit 7 vulnérabilités de types différents, et Semgrep les détecte toutes ;
- quand un test échoue, le CI rickrolle la PR.

| Quoi | Où |
|---|---|
| Workflow modifié | [`.github/workflows/main-jdk17-build.yml`](../.github/workflows/main-jdk17-build.yml) |
| Action rickroll | [`.github/actions/rickroll/action.yml`](../.github/actions/rickroll/action.yml) |
| PR de validation (une vulnérabilité) | [PR #1](https://github.com/KingBrick12/tika/pull/1) |
| PR des 7 vulnérabilités | [PR #2](https://github.com/KingBrick12/tika/pull/2), branche `vulns` |
| PR de démo du rickroll | [PR #3](https://github.com/KingBrick12/tika/pull/3), branche `test-rickroll` |

Les trois PR restent ouvertes et ne doivent pas être fusionnées : elles servent de preuves.

---

## 1. Le workflow

J'ai modifié `main-jdk17-build.yml`, le workflow principal de Tika, plutôt que d'en créer un nouveau.

**Ce que j'ai changé :**

1. **Ajout d'un job `semgrep` avant le build.** Le job `build` déclare `needs: semgrep`. Si Semgrep trouve une nouvelle vulnérabilité, le build ne démarre pas et le pipeline est rouge.
2. **Blocage des *nouvelles* vulnérabilités seulement.** Le module OCR contient déjà 2 alertes dans le code d'origine de Tika (injection de commande dans les `ProcessBuilder` de `TesseractOCRParser`). Avec un simple `semgrep --error`, le CI serait rouge en permanence. J'utilise donc `--baseline-commit`, qui compare avec le commit de base :
   - pour une PR, le commit de base est `base.sha` ;
   - pour un push, c'est `github.event.before`.

   Semgrep ne signale alors que ce que le commit ajoute. Le `checkout` se fait avec `fetch-depth: 0`, pour avoir l'historique nécessaire à cette comparaison.
3. **Règles : `p/java` + `r/java.lang.security`.** Au départ, je n'utilisais que `p/java` (60 règles). Sur mes 7 vulnérabilités, il n'en détectait que 3 : MD5, XXE et SQL. J'ai donc ajouté toutes les règles de sécurité Java du registre Semgrep, ce qui fait 101 règles en tout.
4. **Portée limitée au module OCR.** Le scan et le build ne portent que sur mon module. Le build complet de Tika dure plus de 30 minutes, contre environ 2 minutes pour le module seul. Pour la même raison, j'ai désactivé les autres workflows dans le fork (Windows, JDK 21/25, Docker).
5. **Rapport complet à chaque run.** Avant le scan bloquant, une étape fait un scan complet du module, sans baseline. Le résultat est affiché dans le log et publié en artefact `semgrep-report`. C'est ce qui me sert pour la comparaison avant/après (section 3).

**Comment je l'ai validé :**

| Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|
| Commit sans vulnérabilité (modif du workflow) | ✅ | ✅ semgrep et build passent | [run](https://github.com/KingBrick12/tika/actions/runs/42674216892) |
| Push direct sur `main` avec un MD5 | ❌ | ❌ `use-of-md5`, build non lancé | [run](https://github.com/KingBrick12/tika/actions/runs/42677649121) |
| Revert de ce push | ✅ | ✅ | [run](https://github.com/KingBrick12/tika/actions/runs/42678379427) |
| PR avec un MD5 | ❌ | ❌ `use-of-md5`, build *skipped* | [PR #1](https://github.com/KingBrick12/tika/pull/1) |
| PR avec les 7 vulnérabilités | ❌ | ❌ 10 alertes bloquantes | [PR #2](https://github.com/KingBrick12/tika/pull/2) |

Le push sur `main` avec un MD5 était au départ une erreur de ma part, faite dans l'éditeur web de GitHub. Il a finalement servi de test pour le cas « push ».

---

## 2. Les 7 vulnérabilités

Chaque vulnérabilité est dans son propre commit sur la branche `vulns`, avec un commentaire `Tache 3 - Vx` dans le code. J'ai choisi des endroits qui ont du sens pour un module OCR : un cache de résultats, la lecture de la sortie hOCR, la configuration et les fichiers temporaires.

| # | Type (CWE) | Fichier | Règle Semgrep |
|---|---|---|---|
| V1 | Hachage faible (CWE-328) | `TesseractOCRParser.java` | `use-of-md5` |
| V2 | XXE (CWE-611) | `TesseractOCRParser.java` | `documentbuilderfactory-disallow-doctype-decl-missing` |
| V3 | Injection SQL (CWE-89) | `TesseractOCRParser.java` | `formatted-sql-string`, `jdbc-sqli` |
| V4 | Désérialisation non fiable (CWE-502) | `TesseractOCRConfig.java` | `object-deserialization` |
| V5 | Injection de code (CWE-94) | `TesseractOCRConfig.java` | `script-engine-injection` |
| V6 | Certificats TLS non vérifiés (CWE-295) | `TesseractOCRConfig.java` | `insecure-trust-manager` |
| V7 | Aléatoire prévisible (CWE-330) | `ImagePreprocessor.java` | `weak-random` |

**V1 – MD5 pour la clé de cache OCR** (`ocrCacheKey`)
- **Le code :** l'image est hachée avec MD5 pour retrouver un texte OCR déjà calculé.
- **Le problème :** on sait fabriquer des collisions MD5. Deux images différentes peuvent donc avoir la même clé, et l'une récupère le texte de l'autre.

**V2 – XXE en lisant le hOCR** (`readHocrAsDom`)
- **Le code :** la sortie hOCR de Tesseract (du XML) est lue avec un `DocumentBuilderFactory` par défaut.
- **Le problème :** les DTD et les entités externes restent actives. Un fichier forgé peut faire lire `/etc/passwd` au parseur. C'est d'autant plus pertinent que Tika a déjà eu des CVE XXE.

**V3 – Injection SQL dans le cache** (`findCachedOcr`)
- **Le code :** le nom de fichier, qui vient de l'utilisateur, est concaténé dans la requête SQL.
- **Le problème :** un nom comme `x' OR '1'='1` renvoie tout le cache. Semgrep lève 2 alertes sur cette ligne, une par règle.

**V4 – Désérialisation de la config** (`loadSerialized`)
- **Le code :** `TesseractOCRConfig` est `Serializable`, et je lui ai ajouté un chargement par `ObjectInputStream.readObject()`.
- **Le problème :** sur un flux non fiable, `readObject()` peut instancier n'importe quelle classe du classpath (*gadget chains*) avant même le cast.

**V5 – Expression évaluée par un moteur de script** (`setResizeExpression`)
- **Le code :** le pourcentage de redimensionnement peut être donné sous forme d'expression (`"100 * 2"`), qui est passée telle quelle à `ScriptEngine.eval()`.
- **Le problème :** l'utilisateur peut y mettre n'importe quel code.

**V6 – TrustManager qui accepte tout** (`TrustAllTessdataManager`)
- **Le code :** ce TrustManager est prévu pour télécharger les modèles de langue (tessdata). Ses méthodes de vérification sont vides.
- **Le problème :** une attaque de l'homme du milieu peut remplacer les modèles téléchargés. Semgrep lève 3 alertes, une par méthode.

**V7 – `java.util.Random` pour un nom de fichier temporaire** (`tempImageName`)
- **Le code :** le nom du fichier intermédiaire d'ImageMagick est généré avec `java.util.Random`.
- **Le problème :** ce générateur est prévisible. Un autre utilisateur de la machine peut deviner le nom et créer ou lire le fichier avant Tika. Il faudrait `SecureRandom`, ou `Files.createTempFile`.

J'ai vérifié que les 7 commits compilent et passent Checkstyle et les tests existants : le workflow `tache2-tests` est vert sur la branche `vulns`. Le CI échoue donc **uniquement** à cause de Semgrep.

---

## 3. Rapport Semgrep : avant / après

Il s'agit du scan complet du module (étape « Rapport Semgrep complet »), avec les mêmes 97 règles Java dans les deux cas.

| | Avant (`main`) | Après (`vulns`) |
|---|---|---|
| Alertes | **2** | **12** |
| Run | [run sur main](https://github.com/KingBrick12/tika/actions/runs/42966158977) | [run sur la PR #2](https://github.com/KingBrick12/tika/actions/runs/43780586480) |

**Avant :** 2 alertes `command-injection-process-builder` dans `TesseractOCRParser.java`, aux lignes 507 et 731. Elles sont dans le code d'origine de Tika : Tesseract et ImageMagick sont lancés comme processus externes.

**Après :** les 2 mêmes, plus **10 nouvelles** :

| Nouvelle alerte | Fichier : ligne | Vulnérabilité |
|---|---|---|
| `use-of-md5` | TesseractOCRParser : 626 | V1 |
| `documentbuilderfactory-disallow-doctype-decl-missing` | TesseractOCRParser : 638 | V2 |
| `formatted-sql-string` | TesseractOCRParser : 650 | V3 |
| `jdbc-sqli` | TesseractOCRParser : 650 | V3 |
| `object-deserialization` | TesseractOCRConfig : 633 | V4 |
| `script-engine-injection` | TesseractOCRConfig : 642 | V5 |
| `insecure-trust-manager` (×3) | TesseractOCRConfig : 655, 659, 663 | V6 |
| `weak-random` | ImagePreprocessor : 57 | V7 |

Les 7 vulnérabilités sont toutes détectées, et ce sont les seules nouveautés : les 2 alertes d'origine ne bloquent pas le CI grâce à la baseline.

---

## 4. Rickroll 🎵

Quand un test échoue dans le job `build`, l'étape `Rickroll si un test echoue` (`if: failure()`) appelle mon action réutilisable [`.github/actions/rickroll`](../.github/actions/rickroll/action.yml). L'action :
- met le GIF de Rick Astley dans le résumé du run, avec un « lien vers le détail du test » qui mène à *Never Gonna Give You Up* ;
- sur une PR, commente la PR avec le GIF.

Je voulais d'abord réutiliser [`random-rickroll`](https://github.com/TejasvOnly/random-rickroll), mais elle tourne sous `node12`, que GitHub ne supporte plus, et elle ne fonctionne que quand on ouvre une issue. J'en ai donc écrit une version composite (bash) qui marche sur `push` et sur `pull_request`. J'ai gardé le même GIF.

**Démo :** la [PR #3](https://github.com/KingBrick12/tika/pull/3) ajoute un test qui échoue exprès (`testRickroll` attend une densité de 42 au lieu de 300). Le build échoue, et `github-actions` commente la PR avec le rickroll.

---

*Usage de l'IA : Claude m'a aidé à concevoir le workflow, à écrire les vulnérabilités et à rédiger ce document. J'ai moi-même exécuté et vérifié chaque étape (runs et PR ci-dessus). Les commits correspondants portent la mention `Co-Authored-By: Claude`.*

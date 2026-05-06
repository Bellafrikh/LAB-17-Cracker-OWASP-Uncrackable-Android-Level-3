# LAB 17 : Cracker OWASP Uncrackable Android Level 3
**Auteur :** Zaynab Bellafrikh (4IIR-G2)  
**Institution :** EMSI - École Marocaine des Sciences de l'Ingénieur  

## Objectif

Contourner les protections de l'application Android **UnCrackable Level 3** (OWASP MSTG) en combinant :
- L'analyse statique Java (JADX)
- Le patching smali (apktool)
- L'analyse du binaire natif (Ghidra)
- Le décodage de la clé secrète (Python)

---

## Prérequis

| Outil | Lien / Commande |
|---|---|
| Android Studio (émulateur ARM64, API 30+) | https://developer.android.com/studio |
| Ghidra | https://ghidra-sre.org |
| JADX-GUI | https://github.com/skylot/jadx/releases |
| apktool | `sudo apt install apktool` ou https://apktool.org/docs/install |
| Python 3 | Préinstallé sur la plupart des systèmes |

### Téléchargement de l'APK

```bash
wget https://github.com/OWASP/owasp-mstg/raw/master/Crackmes/Android/Level_03/UnCrackable-Level3.apk
adb install UnCrackable-Level3.apk
```

> En ouvrant l'app, un champ de 24 caractères est affiché — le challenge consiste à trouver la chaîne secrète.

---

## Étape 1 — Analyse statique avec JADX-GUI

1. Ouvrir l'APK dans **JADX-GUI**
2. Naviguer vers `sg.vantagepoint.uncrackable3 → MainActivity`

**Points clés observés :**

- `verifyLibs()` : vérifie le CRC des `.so` et du DEX via la fonction native `baz()`. Si le CRC ne correspond pas → `tampered = 31337`
- `onCreate()` : appelle `showDialog()` si root détecté ou `tampered != 0` → l'app quitte
- `System.loadLibrary("foo")` : charge `libfoo.so` qui contient la vraie vérification du mot de passe

<img width="1600" height="751" alt="image" src="https://github.com/user-attachments/assets/b344558d-5446-4f3a-8ff8-447eb2cf23c9" />

<img width="1366" height="623" alt="image" src="https://github.com/user-attachments/assets/0604aa31-87fb-4fc7-9507-1faea69d3ec1" />

<img width="1380" height="601" alt="image" src="https://github.com/user-attachments/assets/8c5dceaf-bb20-4f29-9eb2-92c5f4303f7b" />

<img width="1317" height="516" alt="image" src="https://github.com/user-attachments/assets/7a4fa68a-c37d-42be-81de-80845d102a07" />

---

## Étape 2 — Décompiler l'APK avec apktool

```bash
apktool d UnCrackable-Level3.apk -o uncrackable3
```

Le dossier `uncrackable3/` contient :
- `smali/` — code Dalvik désassemblé (modifiable)
- `lib/` — bibliothèques natives (`libfoo.so`)

<img width="1087" height="253" alt="image" src="https://github.com/user-attachments/assets/45e0b2b5-6885-4372-bc94-f60d7d170e9b" />

<img width="257" height="471" alt="image" src="https://github.com/user-attachments/assets/619bfed1-8a4c-400b-88d9-99c788310615" />

---

## Étape 3 — Patch smali : supprimer le message « tampered » / root

### 3.1 Ouvrir le bon fichier

Chemin exact :
```
uncrackable3/smali/sg/vantagepoint/uncrackable3/MainActivity.smali
```

La première ligne doit afficher :
```smali
.class public Lsg/vantagepoint/uncrackable3/MainActivity;
```

### 3.2 Localiser le bloc à modifier

Rechercher (`Ctrl+F`) : `showDialog`

Le **2ème résultat** (dans `onCreate`) est le bloc à patcher :

```smali
:cond_0
const-string v0, "Rooting or tampering detected."

.line 127
invoke-direct {p0, v0}, Lsg/vantagepoint/uncrackable3/MainActivity;->showDialog(Ljava/lang/String;)V
```

<img width="1600" height="858" alt="image" src="https://github.com/user-attachments/assets/67d8a08c-b7be-4b74-80ad-64fa75d8061e" />

### 3.3 Appliquer le patch

Remplacer les deux lignes ci-dessus par :

```smali
return-void
```

Résultat :
```smali
:cond_0
return-void

.line 130

:cond_1
new-instance v0, Lsg/vantagepoint/uncrackable3/CodeCheck;
```

### 3.4 Bonus — Neutraliser la méthode showDialog (optionnel)

Remplacer tout le contenu de la méthode `showDialog` par :

```smali
.method private showDialog(Ljava/lang/String;)V
    .locals 3
    return-void
.end method
```

<img width="1206" height="748" alt="image" src="https://github.com/user-attachments/assets/02e1b165-b004-4f8f-9a46-60eff6779117" />

Sauvegarder avec `Ctrl+S`.

<img width="1192" height="207" alt="image" src="https://github.com/user-attachments/assets/aeb28ca7-96fe-478f-92e9-23d07411df7f" />

<img width="1461" height="652" alt="image" src="https://github.com/user-attachments/assets/5d70c7b5-889a-4880-91e8-a5e5aeedcad1" />
<img width="911" height="598" alt="image" src="https://github.com/user-attachments/assets/d802fd4d-8a0b-4676-b747-72770270c6aa" />

<img width="1052" height="137" alt="image" src="https://github.com/user-attachments/assets/3ecceb34-3d8d-4eda-83ee-4a8fd31a07ee" />

<img width="585" height="740" alt="image" src="https://github.com/user-attachments/assets/f4f95e0a-50b0-4b85-bae4-3f0dfc881041" />

---

## Étape 4 — Patch de la librairie native avec Ghidra

1. Copier `libfoo.so` depuis `uncrackable3/lib/x86_64/` (ou `arm64-v8a/`)
2. Ouvrir **Ghidra** → New Project → Import File → sélectionner `libfoo.so`
3. Lancer l'analyse (double-clic sur le fichier dans CodeBrowser)

<img width="961" height="267" alt="image" src="https://github.com/user-attachments/assets/47f22ae9-4552-4f59-82f9-6b0ce6305d1d" />

4. Dans Symbol Tree, chercher `_INIT_0` (fonction dans `.init_array` exécutée au chargement)

<img width="1600" height="840" alt="image" src="https://github.com/user-attachments/assets/7735a92f-3530-4507-9660-015ae12b8b42" />

<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/d3f801ce-ff3a-4363-b7e8-bae241adf52e" />

**Ce que fait `_INIT_0` :**
- Ouvre `/proc/self/maps` et cherche les mots « frida » ou « xposed »
- Utilise `ptrace` pour l'anti-debug
- Si détection → appelle `goodbye()` et plante l'app

**Patch :** Remplacer la première instruction de `_INIT_0` par `RET`
- Menu : `Edit → Patch Instruction` → taper `RET`

<img width="1031" height="288" alt="image" src="https://github.com/user-attachments/assets/c7494873-a387-4660-b477-b1aa43702e04" />

Exporter le fichier patché : `File → Export` → même nom `libfoo.so`

<img width="342" height="238" alt="image" src="https://github.com/user-attachments/assets/61175fd7-a41e-4dee-86fd-94fa0022b925" />

Recopier dans `uncrackable3/lib/arm64-v8a/` (remplace l'ancienne).

<img width="1282" height="150" alt="image" src="https://github.com/user-attachments/assets/38759b1c-71cf-4418-baab-e5dd5aa27880" />

<img width="1112" height="250" alt="image" src="https://github.com/user-attachments/assets/6b624427-35a5-42ce-8d8a-dbf778213e84" />

<img width="1467" height="651" alt="image" src="https://github.com/user-attachments/assets/271c638d-e437-41a3-ba01-6be8750b09ae" />

---

## Étape 5 — Analyser la logique native de vérification

### 5.1 Point d'entrée Java

Dans JADX, `verify(View view)` délègue à `check.check_code(string)` — méthode native dans `libfoo.so`.

### 5.2 Fonction native dans Ghidra

Rechercher dans Symbol Tree : `Java_sg_vantagepoint_uncrackable3_CodeCheck_check_code`

<img width="1135" height="412" alt="image" src="https://github.com/user-attachments/assets/33ab5180-9000-4bd5-9b76-749759b728c6" />

Suivre l'appel vers `FUN_001012c0`.

<img width="1185" height="450" alt="image" src="https://github.com/user-attachments/assets/e5c1443b-7daa-4a45-bbb5-a829c43c41a0" />

### 5.3 Structure de la fonction

La fonction contient un énorme bloc répétitif (90+ fois) :
- Calcul LCG (`0x41c64e6d + 0x3039`)
- `malloc(0x10)` répétés
- Construction d'une liste chaînée opaque

<img width="1141" height="482" alt="image" src="https://github.com/user-attachments/assets/af710476-f009-4f32-905f-d4aedeb906d7" />

> **Ce motif est de l'obfuscation** (signature classique Tigress/O-LLVM). Il sert uniquement à compliquer l'analyse statique.

### 5.4 Constantes importantes (fin de la fonction)

À la fin de `FUN_001012c0`, les données utiles sont écrites dans un buffer :

```
Clé encodée (little-endian, 24 octets) :
1d 08 11 13 0f 17 49 15  0d 00 03 19 5a 1d 13 15
08 0e 5a 00 17 08 13 14
```

### 5.5 Logique de vérification

```
- Longueur attendue : exactement 24 octets (0x18)
- Comparaison séquentielle octet par octet
- XOR entre les octets de référence (DAT_00107040/41/42) et le buffer local
- Parcours par pas de 3 octets jusqu'à uVar4 == 0x18
```

<img width="1216" height="476" alt="image" src="https://github.com/user-attachments/assets/498e8057-2283-4fa5-81d3-b45ef777c6fd" />

---

## Étape 6 — Décodage de la clé secrète

La clé XOR est visible dans le code Java décompilé (JADX) :

```java
private static final String xorkey = "pizzapizzapizzapizzapizz";
```

Script Python de décodage :

```python
# === DÉCODAGE DE LA CLÉ ENCODÉE ===
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"  # 24 octets

secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print("Clé secrète trouvée :", secret.decode())
```
<img width="1035" height="287" alt="image" src="https://github.com/user-attachments/assets/fc0e4210-f954-4594-bf26-de9139c7d12b" />


**Résultat :**
```
🔑 Clé secrète trouvée : making owasp great again
```
<img width="755" height="87" alt="image" src="https://github.com/user-attachments/assets/ae45590f-3dfa-4ea7-9de3-bf105c8f8b9c" />

---

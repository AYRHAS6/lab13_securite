# Lab 13 — Bypass de détection Root avec Objection sur RootBeer Sample

## Environnement

| Composant | Détail |
|-----------|--------|
| OS analyste | Windows 11 |
| Frida | 17.9.1 |
| Objection | v1.12.5 |
| Émulateur | Genymotion — Android 9 (USB) |
| Application cible | `com.scottyab.rootbeer.sample` |

---

## Qu'est-ce qu'Objection ?

Objection est un framework de pentest mobile en ligne de commande, basé sur Frida. Il permet d'effectuer des opérations courantes d'analyse dynamique — bypass root, SSL pinning, exploration du filesystem, dump mémoire — sans écrire de scripts JavaScript. Une seule commande comme `android root disable` suffit à neutraliser les détections root les plus répandues.

---

## Étape 1 — Lancer frida-server sur Genymotion

Avant toute chose, frida-server doit tourner sur l'émulateur :

```powershell
adb shell "/data/local/tmp/frida-server &"
```

<img width="1108" height="54" alt="1" src="https://github.com/user-attachments/assets/735761cf-f8c3-4323-9b4c-b1f619f37735" />

Vérification que frida-server tourne bien :

```powershell
adb shell ps | findstr frida
```

<img width="982" height="63" alt="2" src="https://github.com/user-attachments/assets/a80b0ebc-4ce5-4577-b54f-ace7f7e08a35" />


---

## Étape 2 — Installation d'Objection

Objection s'installe via pipx pour isoler ses dépendances :

```powershell
pip install --user pipx
pipx ensurepath
pipx install objection
```

Ajouter Objection au PATH de la session PowerShell :

```powershell
$env:PATH += ";C:\Users\PC\.local\bin"
```

Vérification :

```powershell
objection --help
```

<img width="756" height="316" alt="4" src="https://github.com/user-attachments/assets/a49e6cd6-505e-4653-9d07-749a82afcaee" />

---

## Étape 3 — Vérifier la version Frida

```powershell
frida --version
```
<img width="400" height="52" alt="3" src="https://github.com/user-attachments/assets/38e94f0a-63db-4834-8224-48d235c58f0e" />


---

## Étape 4 — Lancer le bypass avec Objection

La commande suivante spawne RootBeer Sample directement sous Objection et exécute `android root disable` dès le démarrage de l'app, avant que les checks root ne s'exécutent :

```powershell
objection -n com.scottyab.rootbeer.sample start --startup-command "android root disable"
```

Objection enregistre un job nommé `root-detection-disable` et intercepte chaque méthode de détection root au fur et à mesure que l'app les appelle, en les marquant toutes comme `false` :




<img width="1081" height="514" alt="5" src="https://github.com/user-attachments/assets/4f86e394-8c79-432d-8ec7-ff300c1c612b" />

---

## Résultat — Bypass réussi

Sur l'émulateur Genymotion, RootBeer Sample affiche **NOT ROOTED** avec tous les checks en vert :

<img width="456" height="925" alt="6" src="https://github.com/user-attachments/assets/d8c593a6-df78-4f7f-88f3-d9e825f02c2e" />


---

## Conclusion

Objection simplifie considérablement le bypass de détection root. Là où Frida nécessite un script JavaScript personnalisé et Medusa demande de naviguer dans des menus de modules, Objection réduit l'opération à une seule commande. C'est l'outil idéal pour un pentest mobile rapide, particulièrement efficace contre des bibliothèques de détection connues comme RootBeer.

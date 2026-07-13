# Loth Assurances — Application Étudiante (Démo Live)

Application mobile étudiante **testable sur téléphone**, avec base de données **SQLite** réelle,
backend **FastAPI** et interface **PWA** (installable comme une app Android). Conçue pour la séance
de démonstration Scarab Intelligence × Loth Assurances.

## Ce que la démo montre

1. **Inscription** — l'étudiant saisit : nom, prénom, date de naissance, téléphone, email, matricule,
   université (menu déroulant), faculté (menu déroulant), localisation (menu déroulant), mot de passe.
2. **Validation contre la base existante** — l'inscription n'est acceptée que si le couple
   *(matricule + université)* correspond à un dossier du registre universitaire pré-chargé (table
   `university_registry`). La faculté doit aussi correspondre. Sinon, l'inscription est refusée avec un message clair.
3. **Carte d'assurance virtuelle** générée automatiquement avec : **numéro d'assurance unique**,
   matricule, université, faculté, nom, **QR code**, et **durée de validité** (1 an).
4. **Connexion / déconnexion** (login / logout) avec session.
5. **Rendez-vous** — prendre, **modifier**, **annuler**.
6. **Historique** des rendez-vous et prescriptions, **exportable en PDF**.
7. **Carte téléchargeable en PDF**.

## Lancer la démo (1 commande)

```bash
cd loth_app
bash run.sh
```

Puis ouvrez :
- **Sur l'ordinateur** : http://localhost:8000
- **Sur un téléphone** (même Wi-Fi que le PC) : `http://VOTRE_IP:8000`
  (l'adresse IP exacte est affichée par `run.sh` au démarrage).

### Astuce QR code pour la séance
Générez un QR code pointant vers `http://VOTRE_IP:8000` et projetez-le : chaque participant
scanne et ouvre l'app sur son propre téléphone. Toutes les inscriptions arrivent dans la **même
base SQLite**, que vous pouvez montrer en direct (voir plus bas).

## Comptes de démonstration (matricules valides pré-chargés)

| Matricule  | Université            | Faculté à sélectionner            |
|------------|-----------------------|-----------------------------------|
| `21A417CM` | Université de Yaoundé I | Médecine et Sciences Biomédicales |
| `21B884CM` | Université de Buea    | Lettres et Sciences Humaines      |
| `21C119CM` | Université de Dschang | Agronomie et Sciences Agricoles   |

Il existe aussi **2 800+ matricules** au format `UUnnnnCM` (ex. `010000CM`, `040015CM`…).
Un mauvais matricule fait échouer la validation — utile pour démontrer le contrôle.

## Montrer la base SQLite en direct

```bash
cd loth_app/backend
sqlite3 loth.db "SELECT insurance_number, first_name, last_name, matricule, faculty FROM students;"
sqlite3 loth.db "SELECT * FROM appointments;"
```

## Empaqueter en APK Android (option « les deux »)

La PWA est déjà installable : sur Android/Chrome, ouvrez l'app → menu → **« Installer l'application »** /
**« Ajouter à l'écran d'accueil »**. Elle s'ouvre alors en plein écran, comme une app native.

Pour un **vrai fichier .apk** distribuable :
- **PWABuilder** (le plus simple) : allez sur https://www.pwabuilder.com, entrez l'URL publique de l'app,
  et téléchargez le package Android signé.
- **Bubblewrap** (CLI Google) : `npx @bubblewrap/cli init --manifest https://VOTRE_URL/manifest.json` puis `bubblewrap build`.

> Pour ces deux méthodes, l'app doit être accessible via une **URL publique HTTPS**
> (déploiement sur un VPS/hébergeur). En réseau local (Wi-Fi de la salle), la **PWA via navigateur** suffit pour la démo.

## Scénario de démonstration suggéré (5 min)

1. Ouvrir l'app sur un téléphone → onglet **Inscription**.
2. Saisir un dossier valide (`21A417CM`, Yaoundé I, Médecine) → **la carte apparaît** avec QR + n° d'assurance.
3. Retenter avec un matricule bidon → **refus** : montrer la validation contre la base.
4. Aller dans **Rendez-vous** → en prendre un, le **modifier**, en **annuler** un autre.
5. **Historique** → **télécharger le PDF**.
6. Se **déconnecter**, puis se **reconnecter** avec email + mot de passe.
7. Ouvrir `sqlite3 loth.db` et montrer les enregistrements réels créés pendant la démo.

## Architecture technique

```
loth_app/
├── backend/
│   ├── main.py        API FastAPI (inscription, auth, carte, rendez-vous, historique)
│   ├── database.py    Schéma SQLite + registre universitaire pré-chargé
│   └── loth.db        Base SQLite (créée au lancement)
├── static/
│   ├── index.html     Application mobile PWA (interface complète)
│   ├── manifest.json  Manifeste PWA (installation Android)
│   └── icon-*.png     Icônes de l'app
├── run.sh             Lancement en une commande
└── requirements.txt
```

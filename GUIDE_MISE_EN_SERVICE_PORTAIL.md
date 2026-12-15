# ImmoSuite ERP — Mise en service du portail clients

Le portail unique donne à vos clients un espace en ligne : souscripteurs, apporteurs, locataires, propriétaires, copropriétaires, acquéreurs fonciers, partenaires financiers.
Il se **génère depuis ImmoSuite**, à vos couleurs, puis se publie sur **votre hébergement**.

Durée : environ 1 heure, avec l'accompagnement SANIX Africa.

> L'essai gratuit de 30 jours fonctionne en mode local : la génération du portail n'y est pas disponible. Elle s'active avec la connexion cloud (étape 2).

---

## Avant de commencer

- Un compte **Supabase** (base de données en ligne) et un projet dédié à votre société.
- Un **hébergement web en HTTPS** : Vercel, Netlify ou l'hébergeur de votre site.
- Le logo et les couleurs de votre société.

---

## Étape 1 — Préparer le projet Supabase *(avec SANIX)*

1. Créez un projet Supabase pour votre société.
2. Notez deux informations : l'**URL du projet** (`https://xxx.supabase.co`) et la **clé publique « anon »**.
3. SANIX met en place le schéma des tables ImmoSuite, les règles de sécurité (RLS) et la fonction de connexion `portal-login`.

**Important :** n'utilisez jamais la clé `service_role` dans ImmoSuite. Seule la clé publique `anon` est autorisée, car elle sera visible dans le fichier du portail.

## Étape 2 — Connecter ImmoSuite au cloud

1. Ouvrez **Paramètres → ☁️ Cloud / Sync**.
2. Saisissez l'**URL du projet** et la **clé anon**.
3. Enregistrez, puis vérifiez que l'état indique « synchronisé ».

## Étape 3 — Personnaliser le portail

1. **Paramètres → 🏢 Société** : raison sociale, RCCM, NCC, logo.
2. **Paramètres → 🎨 Portail** : couleurs, textes, image d'accueil, catalogue de biens et programmes visibles.

## Étape 4 — Générer et publier

1. Cliquez sur **📤 Générer le portail public**.
2. Le fichier `portail-unique.html` se télécharge. Il contient déjà votre identité et la connexion cloud.
3. Déposez-le sur votre hébergement HTTPS (renommez-le `index.html` pour en faire la page d'accueil du site).
4. Ouvrez l'adresse publique sur ordinateur **et** sur téléphone.

À refaire à chaque modification du Paramétrage : régénérez, puis redéployez le fichier.

## Étape 5 — Donner les accès et tester

1. Dans ImmoSuite, ouvrez la fiche du client (souscripteur, apporteur, copropriétaire, acquéreur foncier ou partenaire financier) et **générez son code d'accès**.
2. Communiquez-lui, **séparément**, son identifiant (e-mail, téléphone ou n° de dossier) et son code.
3. **Test obligatoire :** connectez-vous vous-même avec un client test, sur le portail publié.

---

## Contrôles avant ouverture au public

- [ ] L'adresse du portail est en **HTTPS**.
- [ ] Seule la clé **anon** est utilisée.
- [ ] Un client test se connecte et ne voit **que ses propres données**.
- [ ] Un mauvais code est refusé.
- [ ] Le logo, les couleurs et les textes sont corrects sur téléphone.
- [ ] Une sauvegarde d'ImmoSuite a été faite avant la mise en service.

## Option : paiement en ligne

Le portail peut proposer le paiement par CinetPay ou PayDunya. Il demande un compte marchand chez l'opérateur et le déploiement de la fonction `pay-initiate` : à planifier avec SANIX dans un second temps.

## Assistance

SANIX Africa — Division Technologies
📞 +225 07 79 18 10 75 · ✉️ sanixafrica699@gmail.com

# Carnet Crédit — Plan complet

## 1. Le produit en une phrase
Un carnet de crédit sur téléphone pour épiciers et petits commerçants : ils notent qui doit combien, rappellent le client par WhatsApp en un clic, et ne perdent plus jamais l'historique.

## 2. Ce qui est déjà construit (dossier `carnet-credit/`)
Une PWA (site installable sur téléphone, fonctionne hors connexion) :
- Liste des clients triée par dette, recherche, total « on me doit X ».
- Ajout d'un crédit ou d'un paiement en 2 clics (montant, note, date).
- Historique par client, suppression d'une opération.
- Rappel WhatsApp : ouvre `wa.me` avec un message prêt (aucune API payante).
- Relevé imprimable / PDF par client.
- Sauvegarde et restauration en fichier JSON.
- Nom de boutique personnalisable dans les rappels.
- Données stockées sur le téléphone (localStorage), pas de compte requis.

**Pour tester** : héberge le dossier (GitHub Pages, Netlify ou Render, tous gratuits), ouvre le lien sur Android/Chrome, menu « Ajouter à l'écran d'accueil ». En local : `python3 -m http.server 8000` dans le dossier (le service worker exige HTTPS ou localhost).

## 3. Ce qui manque avant de vendre (par priorité)
1. **Compte + synchronisation cloud** : sans cela, un téléphone perdu = données perdues. C'est ta promesse de valeur n°1 et ce qui justifie l'abonnement.
2. **Comptage fiable des données** : passer de localStorage à IndexedDB (plus robuste) quand le nombre d'opérations grandit.
3. **Limite de crédit et alertes** par client.
4. **Arabe / darija** (interface RTL) : décisif pour l'adoption auprès des épiciers.
5. **Plusieurs utilisateurs** (patron + employé).
6. **Rapports** : meilleurs et mauvais payeurs, ancienneté des dettes.

## 4. Architecture de la version avec compte

```
PWA (hors ligne, IndexedDB)  <--sync-->  API FastAPI  -->  PostgreSQL
                                            |
                                            +--> Paiement abonnement
```

**Tables**
- `shops(id, name, owner_phone, plan, created_at)`
- `users(id, shop_id, phone, pin_hash, role)`
- `customers(id, shop_id, name, phone, credit_limit, updated_at, deleted_at)`
- `transactions(id, shop_id, customer_id, type, amount, note, date, updated_at, deleted_at)`

**Règles de synchronisation (simples et robustes)**
- Les identifiants sont générés côté téléphone (UUID) : on peut créer hors ligne sans conflit.
- Chaque ligne a `updated_at` ; suppression logique via `deleted_at`.
- `POST /sync` : le téléphone envoie ses changements depuis la dernière synchro, le serveur répond avec les siens. Conflit : la modification la plus récente gagne.
- Les transactions ne se modifient jamais, elles s'ajoutent ou s'annulent : cela évite 95 % des conflits et donne une trace fiable.

**Connexion** : numéro de téléphone + code PIN à 4-6 chiffres (les commerçants n'ont pas tous un e-mail). Un code par SMS/WhatsApp pour récupérer le compte.

**Hébergement** : un petit serveur (5-10 €/mois) pour les 100 premiers clients.

## 5. Prix (à tester, à ajuster)
- **Gratuit** : jusqu'à 30 clients, sans sauvegarde cloud.
- **Pro : environ 20-30 DH/mois** : clients illimités, sauvegarde cloud, plusieurs appareils, relevés PDF, rapports.
- Paiement : le plus pratique pour toi au début est l'encaissement manuel (espèces, virement, mobile money), quand tu visites le commerçant. Vérifie les solutions de paiement en ligne disponibles au Maroc avant de construire un système d'abonnement automatique.
- Calcul : 200 abonnés à 25 DH ≈ 5 000 DH/mois. Le revenu par client est faible, il faut donc du volume et très peu de coûts.

## 6. Plan sur 30 jours

| Semaine | Objectif | Livrable |
|---|---|---|
| 1 | Tester l'app existante sur ton téléphone, l'héberger, la montrer à 5 commerçants | Retours écrits : ce qu'ils aiment, ce qui les bloque |
| 2 | Corriger selon les retours, ajouter l'arabe et la limite de crédit | Version 0.2 |
| 3 | Backend FastAPI + comptes PIN + synchronisation | Sauvegarde cloud fonctionnelle |
| 4 | Installer chez 10 commerçants (tu le fais pour eux), proposer le Pro | **3 premiers clients payants** |

**Indicateurs à suivre** : nombre de commerçants qui l'ouvrent chaque semaine (plus important que le nombre d'installations), nombre de rappels WhatsApp envoyés, nombre de dettes encaissées après rappel.

## 7. Trouver les premiers clients
- **Porte à porte** : 20 épiciers et boutiques de quartier. Montre-leur l'app avec *leur* nom de boutique déjà saisi : c'est ce qui convainc.
- **Phrase d'accroche** : « Tu notes combien de clients te doivent de l'argent ? Je te montre comment tout retrouver en 10 secondes et leur envoyer un rappel WhatsApp. »
- **Groupes WhatsApp et Facebook** de commerçants de ton quartier ou de ta ville.
- **Bouche-à-oreille** : un mois gratuit en Pro pour chaque commerçant qu'il t'amène.
- Fais l'installation toi-même pour les 10 premiers : c'est là que tu apprends le plus.

## 8. Juridique et confiance
- Tu stockes des noms et numéros de personnes qui ne sont pas tes clients (les débiteurs). Au Maroc, la loi 09-08 sur la protection des données personnelles s'applique, avec la CNDP : vérifie les formalités de déclaration avant de lancer la version avec compte.
- Ne partage ni ne revends jamais ces données. Mets-le par écrit dans une page de confidentialité courte.
- Chiffre les connexions (HTTPS) et ne stocke jamais les PIN en clair (hachage).
- Le rappel est envoyé par le commerçant depuis son propre WhatsApp : tu n'envoies rien toi-même, ce qui te protège du spam.

## 9. Risques
- **Monétisation lente** : les commerçants paient peu. Réponse : coûts très bas, volume, et ajout ensuite d'un 2e produit (réservation, bot WhatsApp) vendu aux mêmes clients.
- **Concurrents gratuits** : réponse : simplicité extrême et présence physique chez le commerçant.
- **Perte de données** avant la sync cloud : rappelle aux testeurs d'utiliser « Sauvegarder » régulièrement.
- **Adoption** : si le commerçant doit réfléchir, il retourne à son cahier. Chaque écran doit être utilisable en 2 clics.

## 10. Prochaines étapes concrètes
1. Héberger la PWA et l'installer sur ton téléphone.
2. L'utiliser toi-même avec 5 faux clients pour vérifier chaque écran.
3. La montrer à 5 commerçants et noter leurs réactions.
4. Décider ensuite : j'ajoute l'arabe et le backend de synchronisation.

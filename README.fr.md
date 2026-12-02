<div align="center">

<img src="assets/banner.png" alt="ImmoPilot" width="100%">

**Un espace partagé par résidence, à la place des appels, des groupes WhatsApp et des fichiers Excel.**

[English](README.md) · [Fonctionnalités](docs/features.md) · [Architecture](docs/architecture.md) · [Sécurité et vie privée](docs/security-and-privacy.md)

![Statut](https://img.shields.io/badge/dashboard-termin%C3%A9-2ea44f) ![Statut](https://img.shields.io/badge/app%20r%C3%A9sidents-en%20d%C3%A9veloppement-f59e0b) ![Langues](https://img.shields.io/badge/langues-AR%20%7C%20FR%20%7C%20EN-blue) ![Hébergement](https://img.shields.io/badge/h%C3%A9bergement-sur%20votre%20serveur-6e40c9)

</div>

> **Ce dépôt est une vitrine.** Il présente le produit en captures, schémas et textes. Le code source est privé. Toutes les données affichées sont un jeu de démonstration fictif (« Adel Immo »).

## Le produit

ImmoPilot relie le promoteur, ses responsables de résidence et les résidents de chaque résidence livrée. Une fois les clés remises, la résidence continue d'appeler : une fuite au troisième étage, un propriétaire qui demande où en est sa charge, une assemblée à convoquer, un groupe WhatsApp à quatre cents messages. ImmoPilot réunit demandes, charges, annonces, votes et documents au même endroit.

Conçu pour le marché algérien : **arabe (RTL), français et anglais**, chacun dans sa langue.

Ce n'est ni un système financier, ni un système de sécurité, ni un ERP. Moins de chaos, pas plus de fonctions.

## Trois parties

| Partie | Pour | Technologies |
| --- | --- | --- |
| **Tableau de bord** | Dirigeant et responsables de résidence | Next.js, React, Tailwind CSS |
| **Application résidents** | Propriétaires et occupants (native et/ou web, aux couleurs du promoteur) | Expo, React Native |
| **API** | Les deux ci-dessus | NestJS, PostgreSQL |

Une instance par promoteur, sur son propre serveur ou VPS. Nous n'hébergeons jamais ses données.

## Ce qui fait la différence

- **Vue portefeuille.** Taux de recouvrement, impayés par ancienneté, santé de chaque résidence et liste classée de ce qui demande votre attention.
- **Votre marque, pas la nôtre.** L'application porte le nom et le logo du promoteur. Chaque résidence a son nom, sa couverture et sa galerie.
- **Votre serveur, vos données.** Les données ne sortent que par les notifications (push, SMS, e-mail).
- **Traçabilité.** Chaque modification est journalisée. Les annonces ont un compteur de lecture. Les paiements gardent une preuve et une décision.
- **Données portables.** Export et import CSV par module, avec des clés lisibles.

## Ingénierie en bref

<p align="center">
  <img src="assets/stack.jpg" alt="Stack technique d'ImmoPilot" width="100%">
</p>

- **Monolithe modulaire** NestJS 12 et PostgreSQL : un dossier par domaine, socle commun pour droits, périmètres, pagination et erreurs.
- **Orienté événements.** Les événements métier passent par un bus adossé à BullMQ. Notifications, journal d'audit et effets de bord réagissent aux événements au lieu d'être appelés en direct.
- **Temps réel.** Les notifications arrivent au tableau de bord en server-sent events (SSE), via un proxy de même origine.
- **Contrôle d'accès à deux couches.** CASL dans l'API et sécurité au niveau des lignes dans Postgres, générés depuis une seule configuration et vérifiés par des tests.
- **Asynchrone par règle.** Import et export CSV, mises à jour en masse et purges passent par des tâches en file, jamais dans la requête.
- **Contrat typé de bout en bout.** OpenAPI émis par l'API, types partagés générés, `code` d'erreur stable sur chaque échec.
- **Piloté par les tests.** Unitaires, intégration (vrai Postgres via Testcontainers), bout en bout, composants et Playwright.
- **Déploiements sûrs.** Sauvegarde, migration, vérification, restauration automatique en cas d'échec.
- **Internationalisé dès le départ.** Arabe RTL, français et anglais.

Plus de détails dans [Architecture](docs/architecture.md).

## Visite : tableau de bord

### Portefeuille et résidence

Indicateurs en direct, score de santé par résidence, ancienneté des impayés, tendances de recouvrement et de maintenance.

<p align="center">
  <img src="assets/dashboard/01-portfolio.png" alt="Vue du portefeuille" width="100%">
</p>
<p align="center">
  <img src="assets/dashboard/02-collection.png" alt="Recouvrement et ancienneté des impayés" width="49%">
  <img src="assets/dashboard/03-trends.png" alt="Tendances et opérations" width="49%">
</p>

### Charges et preuves de paiement

Aucun argent n'est manipulé. Le résident dépose une preuve, le gestionnaire l'approuve ou la rejette avec un motif.

<p align="center">
  <img src="assets/dashboard/04-charges.png" alt="Charges à vérifier" width="49%">
  <img src="assets/dashboard/05-charge-detail.png" alt="Détail d'une charge" width="49%">
</p>

### Maintenance, de la demande à la clôture

Statut, responsable, note de traitement, photos et conversation. Une demande sans mise à jour depuis sept jours est signalée en retard.

<p align="center">
  <img src="assets/dashboard/06-maintenance.png" alt="Liste de maintenance" width="49%">
  <img src="assets/dashboard/07-ticket.png" alt="Ticket de maintenance" width="49%">
</p>

### Annonces et messages

<p align="center">
  <img src="assets/dashboard/08-announcement.png" alt="Annonce" width="49%">
  <img src="assets/dashboard/09-conversation.png" alt="Conversation" width="49%">
</p>

### Planning et assemblées

Convocation, vote par résolution, décompte, une voix par propriétaire. Les votes émis en réunion papier peuvent être saisis par un administrateur et sont marqués comme tels.

<p align="center">
  <img src="assets/dashboard/10-planning.png" alt="Calendrier du planning" width="49%">
  <img src="assets/dashboard/11-assembly.png" alt="Assemblée avec vote ouvert" width="49%">
</p>

### Équipe, audit, conformité

Une page d'activité par gestionnaire et un journal d'audit en lecture seule de chaque modification.

<p align="center">
  <img src="assets/dashboard/12-manager.png" alt="Activité d'un gestionnaire" width="49%">
  <img src="assets/dashboard/13-audit-log.png" alt="Journal d'audit" width="49%">
</p>

### Biens, personnes et portabilité des données

Chaque module exporte et importe du CSV avec un sélecteur de colonnes. Un assistant en sept étapes crée une résidence.

<p align="center">
  <img src="assets/dashboard/14-apartments.png" alt="Appartements" width="49%">
  <img src="assets/dashboard/15-accounts.png" alt="Comptes" width="49%">
</p>

### Mode sombre, français, arabe (RTL)

<p align="center">
  <img src="assets/dashboard/16-dark.png" alt="Mode sombre" width="32%">
  <img src="assets/dashboard/17-french.png" alt="Français" width="32%">
  <img src="assets/dashboard/18-arabic-rtl.png" alt="Arabe RTL" width="32%">
</p>

## Visite : application résidents

Application native pour propriétaires et occupants (Expo, React Native). Un même compte ne voit que son propre appartement.

<p align="center">
  <img src="assets/mobile/home.png" alt="Accueil" width="24%">
  <img src="assets/mobile/services.png" alt="Services" width="24%">
  <img src="assets/mobile/charges.png" alt="Charges" width="24%">
  <img src="assets/mobile/charge-detail.png" alt="Preuve de paiement" width="24%">
</p>
<p align="center">
  <img src="assets/mobile/maintenance.png" alt="Demandes de maintenance" width="24%">
  <img src="assets/mobile/messages.png" alt="Messages" width="24%">
  <img src="assets/mobile/assembly-detail.png" alt="Vote d'assemblée" width="24%">
  <img src="assets/mobile/profile.png" alt="Profil" width="24%">
</p>

<p align="center"><sub>Accueil · Services · Charges · Preuve de paiement<br>Maintenance · Messages · Vote d'assemblée · Profil</sub></p>

## Rôles

| Rôle | Périmètre |
| --- | --- |
| Dirigeant | Tout le portefeuille, équipe, journal d'audit, paramètres |
| Administrateur de résidence | Résidences assignées uniquement |
| Propriétaire / occupant principal | Son appartement, charges et votes compris |
| Occupant secondaire | Son appartement, sans les montants ni les avis légaux |

Les droits sont appliqués deux fois : dans l'API et par la sécurité au niveau des lignes de la base. Voir [Architecture](docs/architecture.md).

## Contact

Une démonstration, ou envie de collaborer ?

**Adel Hammouche** · [LinkedIn](https://www.linkedin.com/in/adel-hammouche-aa4b5a1b4/)

---

<sub>© ImmoPilot. Tous droits réservés. Captures et textes non réutilisables sans autorisation.</sub>

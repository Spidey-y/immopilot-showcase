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

<p align="center">
  <img src="assets/hero-residence.png" alt="Vue d'une résidence" width="100%">
</p>

### Charges et preuves de paiement

Aucun argent n'est manipulé. Le résident dépose une preuve, le responsable valide ou refuse avec un motif.

<p align="center">
  <img src="assets/dashboard/15-charges-list.png" alt="Charges" width="49%">
  <img src="assets/dashboard/16-charge-detail.png" alt="Détail d'une charge" width="49%">
</p>

### Maintenance, de la demande à la clôture

<p align="center">
  <img src="assets/dashboard/17-maintenance-list.png" alt="Maintenance" width="49%">
  <img src="assets/dashboard/18-maintenance-ticket.png" alt="Ticket" width="49%">
</p>

### Annonces, messages, planning

<p align="center">
  <img src="assets/dashboard/22-announcement-detail.png" alt="Annonce" width="49%">
  <img src="assets/dashboard/20-message-thread.png" alt="Conversation" width="49%">
</p>
<p align="center">
  <img src="assets/dashboard/24-planning-month.png" alt="Planning" width="100%">
</p>

### Assemblées et vote numérique

Convocation, résolutions, un propriétaire une voix, dépouillement. Un vote exprimé en réunion papier peut être saisi par un administrateur et reste signalé comme tel.

<p align="center">
  <img src="assets/dashboard/26-assembly-detail.png" alt="Assemblée" width="100%">
</p>

### Équipe, audit, conformité

<p align="center">
  <img src="assets/dashboard/04-manager-detail.png" alt="Responsable" width="49%">
  <img src="assets/dashboard/05-company-audit-log.png" alt="Journal d'audit" width="49%">
</p>

### Mise en route et portabilité

<p align="center">
  <img src="assets/dashboard/38-create-residence-wizard.png" alt="Création de résidence" width="49%">
  <img src="assets/dashboard/39-export-csv-dialog.png" alt="Export CSV" width="49%">
</p>

### Mode sombre, français, arabe (RTL)

<p align="center">
  <img src="assets/dashboard/30-portfolio-dark.png" alt="Mode sombre" width="32%">
  <img src="assets/dashboard/34-overview-french.png" alt="Français" width="32%">
  <img src="assets/dashboard/32-portfolio-arabic-rtl.png" alt="Arabe RTL" width="32%">
</p>

## Visite : application résidents

<p align="center">
  <img src="assets/resident-strip.png" alt="Application résidents" width="100%">
</p>

<p align="center">
  <img src="assets/resident/04-home-full.png" alt="Accueil" width="19%">
  <img src="assets/resident/11-charges-list.png" alt="Charges" width="19%">
  <img src="assets/resident/10-maintenance-list.png" alt="Maintenance" width="19%">
  <img src="assets/resident/12-assemblies-list.png" alt="Assemblées" width="19%">
  <img src="assets/resident/14-planning.png" alt="Planning" width="19%">
</p>

## Rôles

| Rôle | Périmètre |
| --- | --- |
| Dirigeant | Tout le portefeuille, équipe, journal d'audit, paramètres |
| Administrateur de résidence | Résidences assignées uniquement |
| Propriétaire / occupant principal | Son appartement, charges et votes compris |
| Occupant secondaire | Son appartement, sans les montants ni les avis légaux |

Les droits sont appliqués deux fois : dans l'API et par la sécurité au niveau des lignes de la base. Voir [Architecture](docs/architecture.md).

## Avancement

| Zone | État |
| --- | --- |
| API, tous les modules métier | Terminé |
| Tableau de bord | Terminé |
| Application résidents | En développement : authentification, accueil, mises à jour, annonces, services et profil sont en place. Les autres écrans suivent |

## Contact

Une démonstration, ou envie de collaborer ?

**Adel Hammouche** · [LinkedIn](https://www.linkedin.com/in/adel-hammouche-aa4b5a1b4/)

---

<sub>© ImmoPilot. Tous droits réservés. Captures et textes non réutilisables sans autorisation.</sub>

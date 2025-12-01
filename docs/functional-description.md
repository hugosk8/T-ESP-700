# Description fonctionnelle

## 1. Collecte des données

### 1.1 Connecteurs de consommation électrique
La plateforme permet à l’utilisateur de connecter ses compteurs électriques ou de déposer ses fichiers historiques de consommation.  
Fonctionnellement, l’utilisateur peut :  
- Se connecter à son compte Linky/Enedis et autoriser la récupération automatique des données journalières ou horaires.  
- Importer manuellement des fichiers CSV fournis par un logiciel tiers ou un fournisseur d’énergie.  
- Vérifier que les données importées sont valides grâce à un contrôle automatique (formats, dates, valeurs manquantes).  
→ L’utilisateur n’a plus besoin de manipulations techniques : la plateforme centralise et standardise toutes les données énergétiques.

### 1.2 Collecte des horaires d’activité
L’utilisateur renseigne les périodes d’ouverture de son entreprise afin d’améliorer la détection d’anomalies.  
L’interface lui permet :  
- De définir les horaires standard (heures/jours ouvrés).  
- De gérer les exceptions (jours fériés, réunions tardives, fermetures exceptionnelles).  
→ Ces horaires servent à distinguer la consommation normale de celle survenant en dehors des périodes prévues.

### 1.3 Collecte des données météo
La plateforme récupère automatiquement la météo locale.  
Fonctionnellement, l’utilisateur bénéficie :  
- De l’intégration automatique de la température, de l’humidité et d’autres facteurs influençant chauffage et climatisation.  
- De données météo historisées, permettant de contextualiser les variations de consommation.  
→ Aucune action nécessaire : les corrélations énergie-météo se font automatiquement.

### 1.4 Imports manuels
L’utilisateur peut téléverser n’importe quel fichier énergétique ou administratif.  
L’interface offre :  
- Un système simple de glisser-déposer.  
- Une vérification instantanée des erreurs (format incompatible, colonnes manquantes…).  
- Des messages explicatifs pour corriger les problèmes.  
→ L’utilisateur peut compléter ou corriger facilement ses données.


## 2. Gestion des données

### 2.1 Normalisation & nettoyage
La plateforme prépare automatiquement les données pour les analyses.  
L’utilisateur bénéficie de :  
- La correction des valeurs incohérentes (pics impossibles, valeurs négatives).  
- L’harmonisation des unités, formats et fuseaux horaires.  
- La fusion automatique des données énergie + météo + horaires.  
→ L’utilisateur consulte des données fiables et prêtes à l’analyse, sans manipulation.

### 2.2 Stockage & historisation
Les données sont stockées, sécurisées et versionnées.  
Fonctionnellement :  
- L’utilisateur peut revenir à un état antérieur de ses données.  
- Il peut visualiser la consommation passée sur n’importe quelle période.  
→ La plateforme conserve un historique complet.

### 2.3 Construction du profil énergétique normal
La plateforme génère automatiquement un profil théorique (“profil normal”).  
Fonctionnellement :  
- L’utilisateur voit une courbe de référence basée sur son activité habituelle, la météo et les saisons.  
- Ce profil sert de base pour identifier les anomalies.  
→ L’utilisateur comprend ce qui constitue une consommation “normale” pour son site.

### 2.4 Versioning des données
L’utilisateur peut :  
- Voir quelles données ont été modifiées ou supprimées.  
- Consulter une version antérieure en cas d’erreur d’import.  
→ La plateforme assure une traçabilité complète.


## 3. Analyse & détection d’anomalies

### 3.1 Modèle de comparaison
L’utilisateur visualise immédiatement les écarts entre consommation réelle et profil normal.  
Fonctionnellement :  
- Une courbe d’écart met en évidence les zones problématiques.  
- Le système calcule automatiquement les dépassements significatifs.  
→ L’utilisateur comprend en un coup d'œil les zones à surveiller.

### 3.2 Détection de surconsommations
Le système indique les consommations anormalement élevées.  
Fonctionnellement :  
- Les surconsommations apparaissent dans le dashboard et dans une liste dédiée.  
- Chaque événement inclut date, durée, amplitude et impact financier.  
→ L’utilisateur identifie les pics coûteux.

### 3.3 Détection de dérives progressives
La plateforme détecte les hausses lentes mais constantes.  
Fonctionnellement :  
- L’utilisateur visualise des tendances sur plusieurs jours/semaines.  
- La plateforme alerte sur les dégradations de performance énergétique.  
→ L’utilisateur peut intervenir avant qu’une dérive devienne coûteuse.

### 3.4 Détection nocturne / hors horaires
La plateforme signale toutes les consommations survenant en dehors des heures définies.  
Fonctionnellement :  
- L’utilisateur voit chaque événement suspect avec sa durée et son coût.  
→ Idéal pour repérer machines oubliées, chauffage laissé actif, etc.

### 3.5 Détection équipements suspects
La plateforme repère des motifs anormaux suggérant un équipement défaillant.  
Fonctionnellement :  
- Elle identifie les heures récurrentes, amplitudes typiques, consommations inhabituelles.  
→ L’utilisateur peut cibler facilement un équipement problématique.

### 3.6 API interne d’analyse
Permet au personnel technique :  
- De consulter la liste des anomalies.  
- De récupérer les détails d’une anomalie.  
- De recalculer les profils après un nouvel import.


## 4. Système de recommandations

### 4.1 Explication des anomalies
Pour chaque anomalie, l’utilisateur obtient :  
- Une description claire (“consommation anormale détectée à 3h du matin”).  
- Un contexte (horaires, météo, profil).  
→ L’utilisateur comprend le pourquoi sans expertise technique.

### 4.2 Causes probables
Le système propose automatiquement des hypothèses :  
- météo extrême,  
- activité exceptionnelle,  
- chauffage/clim,  
- dérive progressive,  
- équipement en surfonctionnement.  
→ L’utilisateur peut comprendre l’origine possible du problème.

### 4.3 Impact financier
L’utilisateur voit :  
- Le coût exact de chaque anomalie,  
- Un cumul mensuel,  
- Un classement des anomalies les plus chères.  
→ L’impact économique est immédiatement visible.

### 4.4 Recommandations d’optimisation
La plateforme propose des actions simples :  
- modifier horaires de chauffage,  
- éteindre certains équipements la nuit,  
- vérifier un appareil suspect,  
- ajuster la climatisation selon la météo.  
→ L’utilisateur a des actions concrètes pour améliorer sa performance énergétique.

### 4.5 Scoring de criticité
Chaque anomalie reçoit un score (faible → critique) basé sur :  
- l’amplitude de l’écart,  
- la durée,  
- la répétition,  
- l’impact financier.  
→ L’utilisateur sait quelles anomalies traiter en priorité.


## 5. Tableau de bord & visualisation

### 5.1 Vue globale
Le dashboard offre :  
- un résumé clair de la consommation totale,  
- les anomalies importantes,  
- les recommandations utiles,  
- les consommations des différents sites.

### 5.2 Courbes temporelles
L’utilisateur peut visualiser :  
- consommation horaire, journalière, hebdomadaire, mensuelle ou annuelle,  
- superposition de périodes,  
- comparaison entre sites.  
→ Une visualisation intuitive pour comprendre les tendances.

### 5.3 Filtres avancés
L’utilisateur peut filtrer par :  
- site ou compteur,  
- période horaire,  
- conditions météo,  
- type de jour (ouvré/week-end).  
→ L’analyse devient personnalisée et fine.

### 5.4 Visualisation des anomalies
Les anomalies apparaissent directement dans les graphiques :  
- points rouges,  
- zones mises en évidence,  
- cartes temporelles.  
→ L’utilisateur comprend quand et où les anomalies se produisent.

### 5.5 Historique
L’utilisateur navigue dans l’historique grâce :  
- à un calendrier,  
- à une timeline,  
- à une liste des événements marquants.

### 5.6 Exports
L’utilisateur peut exporter :  
- les données (CSV),  
- un rapport simple (PDF),  
- une synthèse mensuelle.


## 6. Système d’alertes

### 6.1 Définition
L’utilisateur définit ses alertes personnelles :  
- seuils de surconsommation,  
- anomalies nocturnes,  
- dérives,  
- coûts dépassant un certain montant.

### 6.2 Notifications
Le système envoie :  
- un email,  
- une notification interne,  
- une notification via webhook (intégration externe).

### 6.3 Tableau des alertes
L’utilisateur consulte :  
- les alertes actives,  
- les alertes résolues,  
- les détails et l’historique de chaque alerte.


## 7. Interface utilisateur (SaaS)

### 7.1 Authentification
L’utilisateur accède à la plateforme via :  
- email + mot de passe,  
- session sécurisée (token ou cookie).

### 7.2 Interface
Il accède :  
- au dashboard,  
- à l’analyse détaillée,  
- aux alertes,  
- aux recommandations.

### 7.3 Administration des utilisateurs
L’administrateur peut :  
- créer, modifier ou supprimer un utilisateur,  
- attribuer des rôles (admin, analyste, lecteur…).

### 7.4 Pages recommandations
L’utilisateur voit :  
- une liste des recommandations globales,  
- des conseils liés à des anomalies spécifiques.

### 7.5 Responsive
L’application s’adapte automatiquement aux mobiles, tablettes, PC.


8. Administration

### 8.1 Gestion des entreprises
L’administrateur peut :  
- créer une entreprise cliente,  
- associer des utilisateurs à cette entreprise.

### 8.2 Gestion des sites
Chaque entreprise possède plusieurs sites :  
- ajout, modification, configuration des paramètres (localisation, superficie…).

### 8.3 Configuration des compteurs
L’utilisateur peut :  
- déclarer un compteur,  
- l'associer à une source de données.

### 8.4 Règles internes
L’utilisateur configure :  
- les horaires d’ouverture,  
- les équipements critiques à surveiller.


## 9. Sécurité & conformité

### 9.1 Gestion des mots de passe
Les mots de passe sont protégés par un hachage sécurisé.

### 9.2 Protection des données sensibles
Les données sensibles sont chiffrées en transit et éventuellement au repos.

### 9.3 Protection API
L’utilisateur bénéficie d’un système sécurisé garantissant :  
- authentification obligatoire,  
- limitation de débit,  
- vérification des permissions.

### 9.4 Permissions
Selon le rôle, certaines fonctionnalités sont accessibles ou non.

### 9.5 Logs
Toutes les actions sensibles sont enregistrées pour assurer traçabilité et conformité.


## 10. Infrastructure & monitoring

### 10.1 Hébergement
Le système est déployé automatiquement via un pipeline (CI/CD).

### 10.2 Base de données
L’infrastructure garantit :  
- sauvegardes régulières,  
- restauration possible en cas d’erreur.

### 10.3 Monitoring
L’administrateur technique voit :  
- l’état des serveurs,  
- les logs applicatifs,  
- les anomalies techniques.

### 10.4 Scalabilité
La plateforme adapte ses ressources selon la charge (ex. nombreux imports).

### 10.5 Journalisation technique
Les erreurs et warnings sont collectés pour faciliter leur résolution.

# WBS

## 1. Collecte des données

### 1.1. Connecteurs consommation électrique
- Étudier les formats disponibles (API Linky et CSV)  
- Implémenter le connecteur API Linky  
- Développer l’import de fichiers CSV  
- Mettre en place la validation des données importées  

### 1.2. Collecte horaires d’activité
- Définir le format de stockage du planning  
- Implémenter l’interface de saisie / upload des horaires  
- Ajouter la gestion des jours ouvrés  

### 1.3. Collecte données météo
- Choisir une API météo simple  
- Intégrer l’appel à l’API et récupérer les données quotidiennes  
- Stocker ou mettre en cache les données météo  

### 1.4. Imports manuels
- Développer une interface d’import générique  
- Implémenter la vérification des fichiers importés  
- Gérer les retours d’erreur utilisateur  


## 2. Gestion des données

### 2.1. Normalisation & nettoyage
- Détecter les valeurs manquantes ou aberrantes  
- Uniformiser les unités et formats  
- Fusionner données énergie + météo + horaires dans un dataset cohérent  

### 2.2. Stockage & historisation
- Choisir un type de base de données  
- Modéliser les tables ou collections  
- Ajouter l’historisation via timestamps / versions  

### 2.3. Construction du “profil énergétique normal”
- Définir la méthode de calcul d’un profil énergétique normal  
- Implémenter le calcul automatique  
- Stocker les profils normalisés  

### 2.4. Versioning des données
- Sauvegarder les versions successives des datasets  
- Ajouter une interface/API pour afficher une version ancienne  


## 3. Analyse & détection d’anomalies

### 3.1. Modèle de comparaison
- Choisir la méthode d’écart (différence, ratio, seuil dynamique)  
- Implémenter le calcul de l’écart au profil normal  
- Tester et calibrer sur données fictives puis réelles  

### 3.2. Détection de surconsommations
- Définir les règles de détection  
- Implémenter l’algorithme de détection  
- Afficher les surconsommations dans l’interface  

### 3.3. Détection de dérives progressives
- Mettre en place un calcul de tendance (pente, moyenne glissante)  
- Générer une visualisation liée  

### 3.4. Détection nocturne / hors horaires
- Comparer la consommation à la plage horaire autorisée  
- Marquer les événements suspects  

### 3.5. Détection équipements suspects
- Repérer les consommations trop différentes du profil attendu  
- Identifier les motifs répétitifs (mêmes heures, même amplitude)  

### 3.6. API interne d’analyse (simplifiée)
- Ajouter des requêtes pour lister les anomalies  
- Ajouter une requête pour consulter le détail d’une anomalie  
- Ajouter une requête pour recalculer les profils après un import  


## 4. Système de recommandations

### 4.1. Explication des anomalies
- Créer un ensemble de messages explicatifs  
- Ajouter des règles simples pour personnaliser les explications  
- Afficher l’explication dans le dashboard  

### 4.2. Causes probables (logique simple)
- Définir un ensemble de règles (météo, horaires, tendances)  
- Implémenter le module d’évaluation des règles  
- Associer chaque anomalie à une ou plusieurs causes probables  

### 4.3. Estimation d’impact financier
- Implémenter la formule kWh × prix du kWh  
- Afficher l’impact sur l’interface  

### 4.4. Recommandations d’optimisation
- Définir les règles d’optimisation  
- Générer les recommandations en fonction des anomalies  
- Afficher la liste dans une page dédiée  

### 4.5. Scoring de criticité (simplifié)
- Définir les critères (écart, durée, répétition)  
- Implémenter le calcul du score  
- Afficher la criticité dans la fiche anomalie  


## 5. Tableau de bord & visualisation

### 5.1. Vue globale
- Créer un résumé de la consommation  
- Ajouter une liste simple des sites ou compteurs  

### 5.2. Courbes temporelles
- Intégrer une libraire graphique comme Chart.js ou Recharts  
- Implémenter les vues jour/semaine/mois/année  

### 5.3. Filtres avancés (raisonnables)
- Ajouter un filtre par site  
- Ajouter un filtre par plage horaire  
- Ajouter un filtre météo basique  

### 5.4. Visualisation anomalies
- Afficher les anomalies sur la timeline  
- Montrer les détails au clic  

### 5.5. Historique navigation
- Lister les périodes disponibles  
- Ajouter une navigation par calendrier  

### 5.6. Exports basiques
- Générer un export CSV  
- Générer un PDF simple  


## 6. Système d’alertes

### 6.1. Définition alertes
- Créer un formulaire pour définir une alerte  
- Stocker les règles définies par l’utilisateur  

### 6.2. Notifications
- Envoyer un email via SMTP ou Mailgun  
- Ajouter une notification interne dans l’application  

### 6.3. Tableau d’alertes
- Afficher la liste des alertes actives  
- Ajouter un bouton d’archivage  


## 7. Interface utilisateur (SaaS)

### 7.1. Authentification
- Implémenter système d’authentification  
- Mettre en place un système de session (JWT ou cookie)  

### 7.2. Interface web
- Construire la navigation principale  
- Créer les pages dashboard  
- Créer les pages d’analyse  
- Créer les pages d’alertes  

### 7.3. Administration simple des utilisateurs
- Implémenter CRUD basique  
- Ajouter une gestion simple des rôles  

### 7.4. Pages recommandations
- Afficher la liste des recommandations  
- Afficher le détail d’une anomalie + actions conseillées  

### 7.5. Responsive design
- Concevoir un frontend responsive avec Grilles / Flex box et breakpoints  


## 8. Administration

### 8.1. Gestion des entreprises
- Implémenter CRUD des entreprises  
- Associer utilisateurs → entreprises  

### 8.2. Sites
- Implémenter CRUD des sites  
- Ajouter les paramètres du site  

### 8.3. Configuration des compteurs
- Lier un compteur à une source de données  
- Ajouter une validation simple  

### 8.4. Règles internes
- Implémenter la saisie des heures d’ouverture  
- Gérer une liste simple d’équipements critiques  


## 9. Sécurité (niveau réaliste étudiant)

### 9.1. Mots de passe
- Implémenter le hachage des mots de passe (bcrypt ou argon2)  

### 9.2. Données sensibles
- Forcer le HTTPS  
- Ajouter un chiffrement minimal si nécessaire  

### 9.3. Protection API
- Ajouter un middleware d’authentification  
- Ajouter un rate limit simple  

### 9.4. Permissions
- Vérifier rôle admin/user à chaque requête sensible  

### 9.5. Logs simples
- Journaliser les actions importantes  


## 10. Infrastructure & monitoring (version allégée)

### 10.1. Hébergement
- Mettre en place un pipeline de déploiement simple  

### 10.2. Base de données
- Installer la base  
- Ajouter un script de backup  

### 10.3. Monitoring léger
- Afficher l’état du serveur  
- Afficher les logs applicatifs  

### 10.4. Scalabilité basique
- Ajouter des index dans la base  
- Mettre en place un cache local  

### 10.5. Journalisation technique
- Enregistrer les logs backend  
- Gérer les erreurs et exceptions  

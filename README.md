<p align="center">
  <img src="assets/MyLogo.png" alt="Rue25 GLPI Logo" width="200">
</p>

<h1 align="center">Installation GLPI - Projet Rue25</h1>

# 🛠️ Projet Rue25 : Mise en œuvre de GLPI 10 sur Debian 12

# View Demo on YouTube : https://youtu.be/L4i5MNNFcDU 

## 📌 Présentation du Projet
Ce projet consiste en la mise en place d'un serveur de gestion de parc informatique (Asset Management) et de Helpdesk utilisant **GLPI 10.0.12**. Ce déploiement a été réalisé dans un environnement virtualisé pour répondre aux besoins de l'infrastructure de la société **Rue25**.

## 🏗️ Architecture Système & Réseau
*   **Virtualisation :** Oracle VirtualBox.
*   **Réseau :** Configuration en **Mode Ponté (Bridged)** pour permettre au serveur d'obtenir une adresse IP sur le réseau local physique.
*   **Adressage IP :** Statique (192.168.0.25)[cite: 1].

## 💾 La Pile LAMP (Détails Techniques)
J'ai choisi d'utiliser **Debian 12 (Bookworm)** car cette version supporte nativement **PHP 8.2**, requis pour les dernières fonctionnalités de sécurité de GLPI 10[cite: 1].

| Composant | Version | Rôle |
| :--- | :--- | :--- |
| **OS** | Debian 12 | Serveur hôte stable[cite: 1] |
| **Web** | Apache 2.4 | Serveur HTTP[cite: 1] |
| **DB** | MariaDB 10.11 | Gestion des données SQL[cite: 1] |
| **PHP** | 8.2 | Moteur applicatif[cite: 1] |

## 🛡️ Sécurisation et Hardening
Une attention particulière a été portée à la sécurité de l'infrastructure :
1.  **Base de données :** Exécution du script `mysql_secure_installation` pour supprimer les accès anonymes et sécuriser le compte root[cite: 1].
2.  **Droits d'accès :** Création d'un utilisateur SQL dédié (`adminglpi`) avec des privilèges restreints à la base `db_glpi`[cite: 1].
3.  **Nettoyage Web :** Suppression du répertoire `/install` après la finalisation pour empêcher toute réinitialisation malveillante[cite: 1].

## 🧠 Résolution de Problèmes (Troubleshooting)
Lors de la phase initiale sur **Debian 11.6**, j'ai rencontré des erreurs critiques de partitionnement et de corruption des dépôts (images NetInst et DVD-1)[cite: 1]. 
**Solution :** Migration stratégique vers Debian 12, ce qui a permis de stabiliser le socle LAMP et d'assurer la compatibilité avec les exigences PHP modernes[cite: 1].


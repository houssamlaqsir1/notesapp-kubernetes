
## NotesApp – Kubernetes Deployment

## 📋 Description

Ce projet illustre le déploiement automatisé d'une application web moderne à architecture 3-tiers sur Kubernetes (Minikube), orchestré via Ansible et Terraform.

## Architecture

- Frontend: Nginx + HTML/JS
- Backend: Flask API (Python)
- Database: PostgreSQL

## Accès

Voilà l'URL d'accès : `http://notes.<MINIKUBE_IP>.nip.io`

## Fonctionnalités

- Gestion complète des notes : ajout, consultation et suppression en temps réel
- Persistance des données assurée (PVC + script `init.sql`)
- Point d'accès unique via **Ingress NGINX + nip.io**
- Infrastructure entièrement automatisée du déploiement à la configuration

## Structure
```
notesapp-kubernetes/
├── ansible/
│   ├── inventory.ini
│   └── site.yml                  # Playbook d'orchestration complète
├── app/
│   ├── notes-api/                # API Flask + Dockerfile
│   ├── notes-db/
│   │   └── init.sql              # Initialisation automatique de la base de données
│   └── notes-frontend/           # Interface utilisateur (HTML/JS) + Dockerfile
├── terraform/
│   ├── main.tf
│   ├── namespace.tf
│   ├── database.tf               # PostgreSQL + PVC + ConfigMap
│   ├── api.tf
│   ├── frontend.tf
│   └── ingress.tf                # Configuration Ingress avec rewrite-target
├── docker-compose.yml            # Option de test local rapide
├── nginx.conf                    # Configuration pour docker-compose
└── README.md                     # Documentation du projet
```

## Déploiement Rapide

Depuis WSL (Ubuntu), à la racine du projet :

```bash
ansible-playbook ansible/site.yml --ask-become-pass
```

Le playbook orchestre **TOUT** automatiquement :
1. Installation de Docker, Minikube, kubectl et Terraform
2. Démarrage de Minikube (driver docker)
3. Installation de l'Ingress Controller NGINX
4. Construction des images Docker dans l'environnement Minikube
5. Provisionnement de l'infrastructure complète via Terraform
6. Affichage de l'URL d'accès finale

Une fois le déploiement terminé, ouvrez un **nouveau terminal** et exécutez :

```bash
minikube tunnel    # Laissez cette commande active
```

Puis accédez à l'application depuis votre navigateur Windows :

**http://notes.<IP_AFFICHEE>.nip.io**  
(Exemple : http://notes.192.168.10.15.nip.io)


## Test local rapide

Pour tester l'application rapidement sans Kubernetes :
```bash
docker compose up --build
# → http://localhost
```

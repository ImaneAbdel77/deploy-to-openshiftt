# 🚀 Pipeline DevSecOps sur OpenShift

## 🎯 Objectif du projet
Ce projet met en place un pipeline CI/CD automatisé qui :
1. Compile et teste une application Java (Maven + JDK 17)
2. Analyse le code avec SonarQube
3. Construit et pousse une image Docker
4. Scanne l’image pour les vulnérabilités avec Trivy
5. **Scanne l’application déployée avec OWASP ZAP** (staging)
6. Déploie automatiquement sur OpenShift (staging → production)

---

## 1️⃣ Créer un compte OpenShift Sandbox (gratuit)
Le **Red Hat OpenShift Sandbox** est un environnement gratuit pour tester.

1. Aller sur : [https://developers.redhat.com/developer-sandbox](https://developers.redhat.com/developer-sandbox)
2. Se connecter ou créer un compte Red Hat
3. Lancer le **Developer Sandbox**
4. Une fois dans la console OpenShift :
   - Copier l’URL de l’API (ex : `https://api.sandbox-m2.openshiftapps.com:6443`)
   - Générer un **token de connexion**
     - Cliquer sur votre nom → "Copy Login Command" → copier le `--token=...`

---

## 2️⃣ Prérequis
⚠️ Tous les outils nécessaires sont installés dans une **VM** dédiée :  
- **Docker**
- **Java JDK 17**
- **Maven 3.8.6+**
- **OC CLI** (OpenShift Command Line)
- **Trivy**
- **SonarQube**
- **Zap OWASP**
- **Jenkins** (avec plugins Pipeline, Git, Docker, SonarQube, Credentials Binding)

📌 Vous devez avoir accès à ton VM via SSH pour exécuter et gérer le pipeline.  
Exemple de connexion :
ssh -i ~/.ssh/yourKey.pem azureuser@20.83.156.***

---


## 3️⃣ Structure du projet
```text
.
├── Dockerfile               # Construction de l'image de l'application
├── Jenkinsfile              # Pipeline CI/CD
├── pom.xml                  # Build Maven
├── src/                     # Code source Java
└── openshift-deploy/        # Manifests OpenShift
    ├── staging/             # Manifests pour environnement de test
    └── production/          # Manifests pour production
```



---


## 4️⃣ Configuration Jenkins (dans la VM)

Ajouter les credentials
Dans Jenkins → Gérer Jenkins → Credentials :
* Tokengitlab → token GitLab
* openshift-creds → token OpenShift Sandbox
* SonarQubeServer → serveur SonarQube

  
Créer un job Pipeline
1. Nouveau job → Pipeline
2. SCM : Git → URL du repo → credentials Tokengitlab
3. Branch : main
4. Script : Jenkinsfile
---

## 5️⃣ Lancer le pipeline
Quand vous lancez le pipeline :
1. Jenkins télécharge le code depuis GitLab
2. Compile et teste l’app
3. Analyse avec SonarQube
4. Construit l’image Docker dans la VM
5. Scanne avec Trivy
6. Met à jour les manifests OpenShift
7. Déploie en staging sur OpenShift Sandbox
8. Effectue un scan de sécurité OWASP ZAP sur l’URL staging (attente de 60 secondes avant le scan)
9. Demande validation avant déploiement en production



## 👨‍💻 Réalisé par
- **Imane Abdelkhalk**
- **Hiba Chehboune**

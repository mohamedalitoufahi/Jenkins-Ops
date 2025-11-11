# Jenkins CI/CD demo (avec et sans Helm)

Ce dépôt contient des fichiers d'exemple pour créer deux pipelines Jenkins :
- Déploiement Kubernetes en appliquant des manifests YAML (`Jenkinsfile`)
- Déploiement Kubernetes via Helm (`Jenkinsfile.helm`)

Contenu important :
- `app/` : petite application Node.js (server.js), `Dockerfile` etc.
- `deployment.yaml`, `service.yaml` : manifests pour déploiement sans Helm
- `helm/mon-app` : chart Helm minimal
- `Jenkinsfile` : pipeline pour déploiement via manifests YAML
- `Jenkinsfile.helm` : pipeline pour déploiement via Helm

Pré-requis et notes :
1. Jenkins (exécuté avec Docker ou autre). Exemple :

```powershell
# Lancer Jenkins (docker must be available on the host or use docker:dind/volume)
docker run -d -p 8080:8080 -p 50000:50000 --name jenkins \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

2. Configurer Jenkins :
- Créez des credentials Jenkins :
  - `dockerhub-creds` (Username with password) pour Docker Hub
  - `kubeconfig` (File credential) contenant votre kubeconfig pour accéder au cluster

3. Pour Minikube/Kind :
- Assurez-vous que `kubectl` et `helm` sont installés sur l'agent Jenkins ou disponibles dans l'image utilisée par le pipeline.

4. Remplacez dans les fichiers `votre-dockerhub/mon-app` par votre repository Docker Hub réel.

5. Lancer le pipeline depuis Jenkins (création d'un job Pipeline pointant sur ce repo). Le pipeline construit l'image, la pousse, et met à jour le déploiement Kubernetes.

Commandes utiles (local) :
```powershell
# build & test locally
cd app
docker build -t votre-dockerhub/mon-app:latest .
docker push votre-dockerhub/mon-app:latest

# deploy manifests
kubectl apply -f ../deployment.yaml
kubectl apply -f ../service.yaml

# deploy via helm
helm upgrade --install mon-app helm/mon-app --set image.repository=votre-dockerhub/mon-app --set image.tag=latest
```

Si vous voulez, je peux aussi :
- Générer un `docker-compose` pour Jenkins + dind
- Ajouter un petit job de test unitaire dans le pipeline
- Adapter les Jenkinsfiles pour agents Windows (utiliser `bat` au lieu de `sh`)


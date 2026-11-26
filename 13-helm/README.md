# Helm practice

Notes from my Helm practice. I built a small nginx website, pushed the image to Docker Hub and then deployed it on minikube using a Helm chart.

## What is in this folder

- student-app/ has the Dockerfile and index.html (the website)
- student-chart/ is the Helm chart used to deploy it

## Terms I learned

- Image: a packed version of the app (code and web server). It is built from a Dockerfile.
- Docker Hub: online storage for images. Kubernetes pulls the image from there.
- Pod: the running container inside Kubernetes.
- Deployment: makes sure the number of pods I asked for is always running.
- Service: a fixed address to reach the pods. With NodePort it can be opened from outside the cluster.
- Helm chart: a package that holds all the Kubernetes YAML files.
- values.yaml: the settings of the chart (image, tag, replicas, service type).
- Release: one installed copy of a chart. Mine is called student.

## How it works

    Dockerfile -> docker build -> docker push -> helm install -> pods running -> curl

## Step 1: Build the image and push it

    cd student-app
    docker build -t tahadoctor/student-app:v1 .
    docker push tahadoctor/student-app:v1

The Dockerfile starts from nginx:alpine (a small nginx image) and copies my index.html into the folder nginx serves pages from.

## Step 2: Chart settings

I changed these four things in values.yaml:

    replicaCount: 2
    image.repository: tahadoctor/student-app
    image.tag: "v1"
    service.type: NodePort

## Step 3: Install

    helm lint student-chart
    helm install student ./student-chart
    kubectl get pods
    kubectl get deployment
    kubectl get svc

helm lint checks the chart for mistakes before installing. Both pods should show 1/1 Running.

## Step 4: Check that the app works

    minikube service student-student-chart --url
    curl <the URL it prints>

Output: <h1>Student App v1</h1>

## Step 5: Upgrade to a new version

I changed index.html to v2, built a new image and pushed it:

    docker build -t tahadoctor/student-app:v2 .
    docker push tahadoctor/student-app:v2

Then told Helm to use the new tag:

    helm upgrade student ./student-chart --set image.tag=v2
    helm history student

The pods are replaced one by one (rolling update), so the app stays up during the upgrade.

## Step 6: Rollback

    helm rollback student 1

This takes the release back to revision 1, which is v1 of the app.

## Other commands I used

    helm list                    # installed releases
    helm template student-chart  # shows the final YAML without installing
    helm uninstall student       # removes the release
    kubectl describe pod <name>  # details of a pod
    kubectl logs <name>          # logs of a pod

## Two terminals

- Mac: docker build and docker push (Docker is installed here)
- VM: helm, kubectl and minikube (the cluster is here)

Docker Hub is what connects the two.

## Chart version vs image tag

- Image tag (v1, v2) is the real app version and is set in values.yaml.
- version and appVersion in Chart.yaml are just labels for the chart and the app.

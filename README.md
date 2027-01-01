# College notice board

An Nginx website for academic announcements with a Docker build and a two-replica Kubernetes deployment.

## What the page displays

The sample notices cover the CAT examination schedule, project submissions and registration for technical events. Each notice has a heading, date and message.

To add a notice, copy a `div` with class `notice` in [index.html](index.html) and update its contents. Put the newest notice first because the site displays entries in source order.

## Preview locally

Open [index.html](index.html) directly or run these commands from the repository root with Docker running in Linux container mode. If the host port is busy, change the number before `:80` and use the new port in your browser.

```sh
docker build -t college-notices:local .
docker run --rm -p 127.0.0.1:40011:80 college-notices:local
```

Visit [localhost on port 40011](http://127.0.0.1:40011/). Press Ctrl+C to stop the container.

## Run on Kubernetes

Use a fresh lab namespace in your chosen cluster with a recent `kubectl`. Run these commands from the project root. Use the same namespace for all commands. The cluster needs access to the public `nginx:1.28-alpine` image. Kustomize packages the local HTML in a ConfigMap, so the preview needs no personal Docker Hub account.

```sh
kubectl config current-context
kubectl apply -k .
kubectl rollout status deployment/college-notice-board --timeout=180s
kubectl port-forward service/college-notice-board-service 41011:80
```

Open [the Kubernetes preview](http://127.0.0.1:41011/) while port forwarding runs. If the port is busy, change the number before `:80`. The service is internal to the cluster. Use a separate namespace from any previous NodePort deployment. Stop forwarding with Ctrl+C.

[deployment.yaml](deployment.yaml) is a standalone snapshot for `kubectl apply -f deployment.yaml`. After editing the page, use `kubectl apply -k .` to load the latest files. The [base resources](k8s/resources.yaml) and [mount patch](k8s/site.yaml) work together. Use the complete configuration above.

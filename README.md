# College notice board

An Nginx website for academic announcements with a Docker build and a two-replica Kubernetes deployment.

## What the page displays

The sample notices cover the CAT examination schedule, project submissions and registration for technical events. Each notice has a heading, date and message.

To add a notice, copy a `div` with class `notice` in [index.html](index.html) and update its contents. Put the newest notice first because the site displays entries in source order.

## Preview locally

Open [index.html](index.html) directly or run these commands from the repository root with Docker running.

```sh
docker build -t college-notices:local .
docker run --rm -p 127.0.0.1:8080:80 college-notices:local
```

Visit [localhost on port 8080](http://127.0.0.1:8080/). Press Ctrl+C to stop the container.

## Kubernetes deployment

[deployment.yaml](deployment.yaml) defines 2 replicas and a service named `college-notice-board-service` on NodePort `30011`. After deploying an update, check the heading and date of the first notice.

To use your own build, publish a tagged image to a registry accessible to your lab cluster and set `image` in the manifest to that tag. With `kubectl` pointed at the lab cluster, apply the manifest and check the service.

```sh
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get service college-notice-board-service
```

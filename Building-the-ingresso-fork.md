Updating this image and building the `pubsub` branch might look like:

```
make linux
docker build --platform=linux/amd64 . -t eu.gcr.io/tsw-asgard/gsm-controller:pubsub-$(git rev-parse --short=10 HEAD)
docker push eu.gcr.io/tsw-asgard/gsm-controller:pubsub-$(git rev-parse --short=10 HEAD)
```

An appropriate version of go here is needed.
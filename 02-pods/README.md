# Lab 1.2: Kubernetes Pods

## Objective
Understand Pod creation, lifecycle, resource allocation,
network access, troubleshooting, and deletion.

## Concepts
- Pod API resource
- Container images
- Labels
- CPU and memory requests
- CPU and memory limits
- Pod lifecycle
- ImagePullBackOff
- Port forwarding

## Validation
- Pod reached Ready state.
- Nginx was accessible using localhost:8080.
- Resource allocation was inspected.
- Image pull failure was investigated.
- Pod was successfully recreated.

## Cleanup
The Nginx Pod was deleted.

## Key Learning
Pods are the smallest deployable units in Kubernetes.
For production applications, controllers such as Deployments
are generally preferred over standalone Pods.

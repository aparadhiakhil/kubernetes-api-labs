# Lab 1.4: Kubernetes Deployments

## Objective

Understand Deployment lifecycle management,
scaling, rolling updates, rollback, and self-healing.

## Topics Covered

- Deployment API
- ReplicaSet ownership
- Pod templates
- RollingUpdate strategy
- maxSurge and maxUnavailable
- Readiness probes
- Liveness probes
- Deployment scaling
- Rollout history
- Rollbacks
- Resource requests and limits

## Exercises

1. Created an Nginx Deployment.
2. Verified ReplicaSet and Pod ownership.
3. Accessed Nginx through port forwarding.
4. Scaled replicas from two to three.
5. Performed a rolling image update.
6. Simulated an image-pull failure.
7. Rolled back to a healthy version.
8. Verified resource allocation.
9. Deleted the Deployment.

## Key Learning

Deployments manage ReplicaSets and provide
declarative application updates and rollbacks.

## Cleanup

kubectl delete -f nginx-deployment.yaml

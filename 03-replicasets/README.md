# Lab 1.3: Kubernetes ReplicaSets

## Objective

Understand ReplicaSet creation, Pod ownership,
self-healing, scaling, and resource management.

## Concepts

- ReplicaSet controller
- Desired state
- Label selectors
- Pod templates
- Owner references
- Self-healing
- Horizontal scaling
- Resource requests and limits

## Exercises

1. Created a ReplicaSet with two replicas.
2. Inspected ReplicaSet-managed Pods.
3. Deleted a Pod to test self-healing.
4. Scaled the ReplicaSet to three replicas.
5. Compared CPU and memory requests.
6. Scaled down to one replica.
7. Accessed Nginx using port forwarding.
8. Deleted the ReplicaSet.

## Resource Configuration

| Resource | Request per Pod | Limit per Pod |
|---|---|---|
| CPU | 50m | 200m |
| Memory | 64Mi | 128Mi |

## Key Learning

ReplicaSets maintain a specified number of Pods.

Deployments manage ReplicaSets and provide additional
features such as rolling updates and rollbacks.

## Cleanup

Delete the ReplicaSet:

kubectl delete -f nginx-replicaset.yaml

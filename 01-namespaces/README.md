## Objective
Understand Kubernetes Namespace API resources.

## Concepts
- Namespace creation
- Labels and annotations
- Resource isolation
- Namespace lifecycle

## Commands
- kubectl apply ns <name>
- kubectl get ns <name> -o yaml (or) -o jsonpath='{.metadata.name}' (or) --show-labels
- kubectl describe ns <name>
- kubectl label ns <name> key=value
- kubectl delete ns <name>
- kubectl label ns <name> key-

## Validation
Namespaces were created, inspected, modified, and deleted.

## Key Learning
Namespaces logically organize Kubernetes resources.
Network isolation requires additional configuration.

## Cleanup
All lab namespaces were deleted.

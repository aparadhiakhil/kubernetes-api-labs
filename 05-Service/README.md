# Lab 1.5: Kubernetes Services

## Objective

Understand Kubernetes Service discovery, routing,
network exposure, and troubleshooting.

## Topics

- ClusterIP
- NodePort
- LoadBalancer
- ExternalName
- Headless Services
- DNS discovery
- EndpointSlices
- Service selectors
- Port forwarding

## Exercises

1. Deployed Nginx with two replicas.
2. Created and tested a ClusterIP Service.
3. Created a NodePort Service.
4. Inspected LoadBalancer behavior on Kind.
5. Created an ExternalName Service.
6. Tested Headless Service DNS.
7. Troubleshot a mismatched Service selector.
8. Compared node resource allocations.
9. Cleaned up all lab resources.

## Key Learning

Services provide stable networking for applications
even when their underlying Pods change.

## Cleanup

Delete all manifests after completing the exercises.

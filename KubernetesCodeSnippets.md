# Kubernetes Code Snippets

### Get previous logs with specific date range

```sh
kubectl logs <podname> -n <namespace> --previous awk '$0 > "2024-10-17 00:00:00"' | awk '$0 < "2024-10-18 00:00:00"'
```
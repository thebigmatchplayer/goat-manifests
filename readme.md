The deployment is architected into three functional layers:

1.  **Execution Layer (Geth):** Processes transactions and manages the Ethereum Virtual Machine (EVM) state.
2.  **Consensus Layer (Goat):** Handles PoS logic and network agreement, communicating with Geth via a high-speed IPC Unix socket.
3.  **Observability Layer (Exporter):** A custom Go service that scrapes JSON-RPC data and exposes Prometheus-compatible metrics.



### Performance Features
- **Zero-Latency IPC:** Geth and Goat share a Unix socket (`geth.ipc`) through a shared volume, avoiding the overhead of the network stack.
- **Static Persistence:** Uses `hostPath` PersistentVolumes with manual binding (`storageClassName: ""`) to ensure blockchain chaindata (500Gi+) remains stable across pod restarts.
- **Internal Service Mesh:** Uses Kube-DNS (`geth.goat.svc.cluster.local`) for resilient internal communication.

## 📂 File Registry

| File | Resource | Purpose |
| :--- | :--- | :--- |
| `namespace.yaml` | `Namespace` | Logical isolation for the `goat` resources. |
| `geth-data.yaml` | `PV/PVC` | Static storage for the Execution chaindata (500Gi). |
| `geth-deploy.yaml` | `Deployment` | Execution client (ghcr.io/goatnetwork/goat-geth:v0.4.0). |
| `geth-svc.yaml` | `Service` | Exposes Geth RPC (8545) and WebSocket (8546). |
| `goat-data.yaml` | `PV/PVC` | Static storage for the Consensus state (100Gi). |
| `goat-deploy.yaml` | `Deployment` | Consensus client (ghcr.io/goatnetwork/goat:v0.4.2). |
| `goat-svc.yaml` | `Service` | Exposes Cosmos-SDK API (1317) and gRPC (9090). |
| `exporter-deploy.yaml`| `Deployment` | Custom exporter (dharrsankube/goat-exporter:latest). |
| `secret.yaml` | `Secret` | Stores the internal RPC connection string. |
| `ingress.yaml` | `Ingress` | Traefik routing for `rpc.goat.local` and `metrics.goat.local`. |

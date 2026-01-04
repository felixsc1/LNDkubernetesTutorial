# LND Lightning Network Tutorial on Kubernetes

<img src="assets/bitcoin-lightning-card-image.jpg" alt="Bitcoin Lightning Network" width="50%">

## Background

This tutorial is a guide to run the [LND Lightning Network tutorial](https://github.com/lightningnetwork/lnd/tree/master/docker) on Kubernetes on minikube. I noticed that the Docker Compose setup from the official LND repository has not been updated for a long time. It was not working for me on Windows, and docker is generally not as reliable when it comes to complex inter-container interactions (problems with networking and shared volumes).

This Kubernetes solution works for me without any hassle.

## Prerequisites

**minikube** installed and running, **kubectl** (installed with minkube), **Docker** installed (for building local images), **PowerShell** (This tutorial is written for Windows)

Clone this repository, then clone the official [LND repository](https://github.com/lightningnetwork/lnd) inside it (so its in the /lnd subfolder).

## Architecture

The setup creates three pods in a Kubernetes cluster:

```mermaid
graph TB
    subgraph k8s [Kubernetes Cluster]
        btcd[btcd Pod]
        alice[Alice LND Pod]
        bob[Bob LND Pod]

        btcd --> sharedRpc[(shared-rpc PVC)]
        alice --> sharedRpc
        bob --> sharedRpc

        btcd --> bitcoinData[(bitcoin-data PVC)]
        alice --> aliceData[(alice-lnd PVC)]
        bob --> bobData[(bob-lnd PVC)]

        btcdSvc[btcd Service] --> btcd
        aliceSvc[alice Service] --> alice
        bobSvc[bob Service] --> bob
    end
```

PVC stands for Persistent Volume Claim, a way to persist data between containers.

## Setup Instructions

### 1. Start minikube with Docker driver

```powershell
minikube start --driver=docker
```

### 2. Configure Docker environment for minikube

```powershell
# This allows minikube to use local Docker images
minikube docker-env | Invoke-Expression
```

### 3. Build the required Docker images

#### Build btcd image:

```powershell
cd lnd/docker/btcd
docker build -t btcd:latest .
```

#### Build LND image:

```powershell
cd ..\..  # Back to lnd root directory
docker build -f dev.Dockerfile -t lnd:latest .
```

### 4. Deploy to Kubernetes

```powershell
# Create ConfigMap with environment variables
kubectl apply -f k8s/configmap.yaml

# Create PersistentVolumeClaims for storage
kubectl apply -f k8s/pvc.yaml

# Deploy btcd
kubectl apply -f k8s/btcd-deployment.yaml

# Wait for btcd to be ready (optional)
kubectl wait --for=condition=ready pod -l app=btcd --timeout=300s

# Deploy Alice
kubectl apply -f k8s/alice-deployment.yaml

# Deploy Bob
kubectl apply -f k8s/bob-deployment.yaml

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod -l app=alice --timeout=300s
kubectl wait --for=condition=ready pod -l app=bob --timeout=300s
```

### 5. Check deployment status

```powershell
kubectl get pods
kubectl get services
kubectl get pvc
```

## Tutorial Walkthrough

The following covers the original LND tutorial, which did not actually explain the reasoning behind each step. For this, I created a separate document called [Further_Explanations.md](Further_Explanations.md) that references each step with additional explanations (Generated with Grok).

### Create persistent volumes for Alice and Bob (already handled by PVCs)

The PVCs `alice-lnd` and `bob-lnd` serve the same purpose as the Docker volumes.

### Run Alice container and log into it

```powershell
# Get Alice pod name
kubectl get pods -l app=alice -o jsonpath='{.items[0].metadata.name}'
# or simply
kubectl get pods # name of alice pod shows up in the list

# Log into Alice (replace <alice-pod-name> with actual name)
kubectl exec -it <alice-pod-name> -- bash
```

### Generate a new backward compatible nested p2sh address for Alice

```bash
alice $ lncli --network=simnet newaddress np2wkh
```

Note the address returned (e.g., `S1234567890abcdef...`)

### Set Alice's address as mining address for btcd

```powershell
# Update the ConfigMap with Alice's address
kubectl patch configmap lnd-config --type merge --patch '{\"data\":{\"MINING_ADDRESS\":\"<alice-address>\"}}'

# Restart btcd pod to pick up the new mining address
kubectl rollout restart deployment btcd
```

### Generate 400 blocks

```powershell
# Get btcd pod name
kubectl get pods -l app=btcd -o jsonpath='{.items[0].metadata.name}'

# Generate blocks (replace <btcd-pod-name> with actual name)
kubectl exec <btcd-pod-name> -- /start-btcctl.sh generate 400
```

### Check that segwit is active

```powershell
kubectl exec <btcd-pod-name> -- sh -c "/start-btcctl.sh getblockchaininfo | grep -A 1 segwit"
```

### Check Alice's balance

```bash
alice $ lncli --network=simnet walletbalance
```

### Run Bob and log into it

```powershell
# Get Bob pod name
kubectl get pods -l app=bob -o jsonpath='{.items[0].metadata.name}'

# Log into Bob (replace <bob-pod-name> with actual name)
kubectl exec -it <bob-pod-name> -- bash
```

### Get Bob's identity pubkey

```bash
bob $ lncli --network=simnet getinfo
```

Note the `identity_pubkey` from the output.

### Connect Alice to Bob

```bash
# Get Bob's service IP
kubectl get service bob -o jsonpath='{.spec.clusterIP}'

alice $ lncli --network=simnet connect <bob_pubkey>@<bob_service_ip>
```

### Check peers on both sides

```bash
alice $ lncli --network=simnet listpeers
bob $ lncli --network=simnet listpeers
```

### Open channel between Alice and Bob

```bash
alice $ lncli --network=simnet openchannel --node_key=<bob_identity_pubkey> --local_amt=1000000
```

### Include funding transaction in block

```powershell
kubectl exec -it <btcd-pod-name> -- /start-btcctl.sh generate 3
```

### Check that channel was opened

```bash
alice $ lncli --network=simnet listchannels
```

### Send payment from Alice to Bob

```bash
# Create invoice on Bob
bob $ lncli --network=simnet addinvoice --amt=10000

# Send payment from Alice (use the payment_request value from Bob's invoice)
alice $ lncli --network=simnet sendpayment --pay_req=<encoded_invoice>
```

### Check channel balances

```bash
alice $ lncli --network=simnet channelbalance
bob $ lncli --network=simnet channelbalance
```

### Close the channel

```bash
# Get channel point from listchannels output
alice $ lncli --network=simnet listchannels

# in includes a line: "channel_point": "abc123def456...:0"
# split by colon: funding_txid would be abc123def456... and output_index is 0

# Close channel (replace with actual values)
alice $ lncli --network=simnet closechannel --funding_txid=<funding_txid> --output_index=<output_index>
```

### Include close transaction in block

```powershell
kubectl exec -it <btcd-pod-name> -- /start-btcctl.sh generate 3
```

### Check final balances

```bash
alice $ lncli --network=simnet walletbalance
bob $ lncli --network=simnet walletbalance
```

## Troubleshooting

### Check pod logs

```powershell
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
```

### Check pod status

```powershell
kubectl describe pod <pod-name>
```

### Restart a pod

```powershell
kubectl delete pod <pod-name>
```

### Clean up everything

```powershell
# If you want to reset everything, delete the created resources:
kubectl delete -f k8s/bob-deployment.yaml
kubectl delete -f k8s/alice-deployment.yaml
kubectl delete -f k8s/btcd-deployment.yaml
kubectl delete -f k8s/pvc.yaml
kubectl delete -f k8s/configmap.yaml

# or simply delete the minikube cluster to free up all resources
minikube delete
```

## Key Differences from Docker Compose

1. **Shared Volume**: Uses hostPath PVC for shared RPC certificates (minikube limitation)
2. **DNS Resolution**: Uses Kubernetes service names instead of Docker links
3. **Environment Variables**: Managed via ConfigMap instead of docker-compose environment
4. **Interactive Access**: Use `kubectl exec` instead of `docker exec`
5. **Mining Address**: Set via ConfigMap update and pod restart

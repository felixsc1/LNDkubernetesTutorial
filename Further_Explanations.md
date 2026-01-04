# Lightning Network Tutorial: Explained for Beginners

This document is a companion to the original Kubernetes-based tutorial on using the LND (Lightning Network Daemon) in a simulated network (simnet). The original tutorial focuses on concise step-by-step Kubernetes commands for setting up two nodes (Alice and Bob), funding them, opening a channel, making a payment, and closing the channel. To keep that README clean and readable as a quick reference, I've created this separate guide.

Here, I'll:

- Reference each step from the original tutorial.
- Provide easy-to-understand explanations of **what's happening** and **why it's important**, assuming you're new to the Lightning Network (LN). I'll explain key concepts like on-chain vs. off-chain transactions, channels, and invoices in simple terms.
- Include equivalent commands for a **non-Kubernetes setup** (e.g., running LND directly on your local machine). This assumes you have LND and btcd (a Bitcoin daemon for testing) installed locally. For simnet testing on a single machine:
  - Run btcd with simnet mode: `btcd --simnet --rpcuser=user --rpcpass=pass --miningaddr=your-mining-address`.
  - Run two LND instances: one for Alice (e.g., `lnd --bitcoin.simnet --bitcoin.node=btcd --btcd.rpchost=localhost:18556 --btcd.rpcuser=user --btcd.rpcpass=pass --lnddir=~/.lnd-alice --rpcport=10001 --restport=8081`) and one for Bob (similar, but `--lnddir=~/.lnd-bob --rpcport=10002 --restport=8082`).
  - Use `lncli` with flags like `--rpcserver=localhost:10001 --network=simnet` for Alice, and `--rpcserver=localhost:10002 --network=simnet` for Bob.
  - For mining blocks, use `btcctl --simnet --rpcuser=user --rpcpass=pass generate 400`.

If you're new to LN: The Lightning Network is a layer-2 protocol on top of Bitcoin that allows fast, cheap off-chain payments. It uses "channels" (like shared bank accounts) between nodes to route payments without always touching the main Bitcoin blockchain (which is slow and expensive). Simnet is a local test network for development.

---

### Step 1: Create persistent volumes for Alice and Bob (already handled by PVCs)

**Reference to Original:** The PVCs `alice-lnd` and `bob-lnd` serve the same purpose as the Docker volumes.

**Explanation:** Persistent volumes (or PVCs in Kubernetes) are like dedicated storage spaces for your LND nodes. LND stores important data like your wallet, channels, and keys here. Without persistent storage, if your container restarts, you'd lose everything—like starting from scratch each time. This step ensures Alice and Bob's data survives pod restarts. Why? Security and reliability—LN deals with real money (even in simnet), so data loss could mean losing funds or connections.

**Non-Kubernetes Equivalent:** If running locally, LND uses directories like `~/.lnd` by default. Create separate directories for Alice and Bob:

```bash
mkdir ~/.lnd-alice
mkdir ~/.lnd-bob
```

(Then start LND with `--lnddir=~/.lnd-alice` for Alice, etc., as mentioned above.)

---

### Step 2: Run Alice container and log into it

**Reference to Original:**

```powershell
# Get Alice pod name
kubectl get pods -l app=alice -o jsonpath='{.items[0].metadata.name}'
# or simply
kubectl get pods # name of alice pod shows up in the list

# Log into Alice (replace <alice-pod-name> with actual name)
kubectl exec -it <alice-pod-name> -- bash
```

**Explanation:** This starts Alice's LND node (think of Alice as one participant in the network) and logs you into its shell to run commands directly. Why? LND runs as a daemon (background process), and `lncli` is its command-line tool for interacting with it. In Kubernetes, pods are like isolated environments, so you "exec" into them. This sets up Alice to connect to the Bitcoin network (via btcd) and start listening for LN connections.

**What is an RPC server?** RPC stands for "Remote Procedure Call"—it's a way for programs to communicate with each other over a network. When LND runs, it starts an RPC server that listens for commands. When you run `lncli`, it sends requests to this RPC server (like "get my wallet balance" or "open a channel"). The RPC server processes these requests and returns the results. Think of it like a waiter in a restaurant: you (the client using `lncli`) place an order, and the waiter (the RPC server) takes it to the kitchen (LND's core functions) and brings back your food (the response). In the non-Kubernetes setup, you specify which RPC server to connect to with `--rpcserver` because multiple LND instances might be running on different ports.

**Non-Kubernetes Equivalent:** Assuming you've started LND for Alice in the background (e.g., `lnd --lnddir=~/.lnd-alice ... &`), you don't need to "log in"—just use `lncli` directly from your terminal:

```bash
lncli --rpcserver=localhost:10001 --network=simnet getinfo  # Example to check if Alice is running
```

All future Alice commands will use this `lncli` prefix. The `--rpcserver=localhost:10001` tells `lncli` to connect to Alice's RPC server running on port 10001.

---

### Step 3: Generate a new backward compatible nested p2sh address for Alice

**Reference to Original:**

```bash
alice $ lncli --network=simnet newaddress np2wkh
```

Note the address returned (e.g., `S1234567890abcdef...`)

**Explanation:** This creates a new Bitcoin address for Alice to receive funds. "np2wkh" means "nested pay-to-witness-key-hash," a type of SegWit address that's backward-compatible (works with older wallets). Why? In simnet, we need to fund Alice's wallet with test coins to open channels. Channels require on-chain Bitcoin to "lock up" as collateral. Without funds, Alice can't participate in LN.

**Non-Kubernetes Equivalent:** Same command, but with Alice's RPC server:

```bash
lncli --rpcserver=localhost:10001 --network=simnet newaddress np2wkh
```

---

### Step 4: Set Alice's address as mining address for btcd

**Reference to Original:**

```powershell
# Update the ConfigMap with Alice's address
kubectl patch configmap lnd-config --type merge --patch '{\"data\":{\"MINING_ADDRESS\":\"<alice-address>\"}}'

# Restart btcd pod to pick up the new mining address
kubectl rollout restart deployment btcd
```

**Explanation:** Btcd is a simulated Bitcoin node that "mines" blocks in simnet. Setting the mining address tells btcd to send newly mined coins to Alice. Why? In real Bitcoin, miners get rewards; in simnet, this quickly funds Alice without waiting for real mining. Restarting applies the change—ConfigMaps are like shared config files in Kubernetes.

**Non-Kubernetes Equivalent:** If running btcd locally, stop and restart it with the `--miningaddr=<alice-address>` flag:

```bash
# Stop existing btcd, then restart:
btcd --simnet --rpcuser=user --rpcpass=pass --miningaddr=<alice-address>
```

---

### Step 5: Generate 400 blocks

**Reference to Original:**

```powershell
# Get btcd pod name
kubectl get pods -l app=btcd -o jsonpath='{.items[0].metadata.name}'

# Generate blocks (replace <btcd-pod-name> with actual name)
kubectl exec <btcd-pod-name> -- /start-btcctl.sh generate 400
```

**Explanation:** This mines 400 blocks on the simnet blockchain, sending rewards to Alice's address. Why 400? Bitcoin's SegWit activation requires a certain number of blocks (in simnet, it's faster). This funds Alice with ~200 BTC (50 BTC per block, minus the first 100 immature blocks). Blocks confirm transactions—essential for LN, as channels start with an on-chain funding transaction.

**Non-Kubernetes Equivalent:**

```bash
btcctl --simnet --rpcuser=user --rpcpass=pass generate 400
```

---

### Step 6: Check that segwit is active

**Reference to Original:**

```powershell
kubectl exec <btcd-pod-name> -- sh -c "/start-btcctl.sh getblockchaininfo | grep -A 1 segwit"
```

**Explanation:** SegWit (Segregated Witness) is a Bitcoin upgrade that enables LN by allowing more efficient transactions and fixing malleability issues. This command checks if it's activated on the chain. Why? LN relies on SegWit for secure channel operations—without it, features like multi-signature channels wouldn't work safely.

**Non-Kubernetes Equivalent:**

```bash
btcctl --simnet --rpcuser=user --rpcpass=pass getblockchaininfo | grep -A 1 segwit
```

---

### Step 7: Check Alice's balance

**Reference to Original:**

```bash
alice $ lncli --network=simnet walletbalance
```

**Explanation:** This shows how much Bitcoin Alice has in her on-chain wallet. Why? After mining, confirm funds are available. LN uses these funds for channel capacity—e.g., to open a channel with 1,000,000 satoshis (0.01 BTC).

**Non-Kubernetes Equivalent:**

```bash
lncli --rpcserver=localhost:10001 --network=simnet walletbalance
```

---

### Step 8: Run Bob and log into it

**Reference to Original:** Similar to Step 2, but for Bob.

**Explanation:** Bob is the second node, like a counterparty to Alice. Logging in sets up Bob to connect and form channels. Why? LN is peer-to-peer; you need at least two nodes to demonstrate channels and payments.

**Non-Kubernetes Equivalent:** Start LND for Bob (similar to Alice), then use `lncli --rpcserver=localhost:10002 --network=simnet`.

---

### Step 9: Get Bob's identity pubkey

**Reference to Original:**

```bash
bob $ lncli --network=simnet getinfo
```

Note the `identity_pubkey` from the output.

**Explanation:** The pubkey is Bob's unique identifier on the LN (like a public key in cryptography). Why? Nodes use pubkeys to connect and open channels securely—it's how Alice knows she's talking to the real Bob.

**Non-Kubernetes Equivalent:**

```bash
lncli --rpcserver=localhost:10002 --network=simnet getinfo
```

---

### Step 10: Connect Alice to Bob

**Reference to Original:**

```bash
# Get Bob's service IP
kubectl get service bob -o jsonpath='{.spec.clusterIP}'

alice $ lncli --network=simnet connect <bob_pubkey>@<bob_service_ip>
```

**Explanation:** This establishes a peer connection between Alice and Bob. Why? Before opening a channel, nodes must be connected to exchange data. In Kubernetes, use the service IP; in real LN, it'd be IP:port or Tor onion.

**Non-Kubernetes Equivalent:** Assuming Bob listens on localhost:9736 (default LN port, but configure if needed):

```bash
lncli --rpcserver=localhost:10001 --network=simnet connect <bob_pubkey>@localhost:9736
```

---

### Step 11: Check peers on both sides

**Reference to Original:**

```bash
alice $ lncli --network=simnet listpeers
bob $ lncli --network=simnet listpeers
```

**Explanation:** Verifies the connection. Why? Ensures no issues before proceeding—LN payments route through peers.

**Non-Kubernetes Equivalent:** Same, with respective `--rpcserver` flags.

---

### Step 12: Open channel between Alice and Bob

**Reference to Original:**

```bash
alice $ lncli --network=simnet openchannel --node_key=<bob_identity_pubkey> --local_amt=1000000
```

**Explanation:** This creates a payment channel: Alice locks 1,000,000 satoshis (local_amt) in a shared on-chain transaction. Why? Channels enable unlimited off-chain payments between parties without blockchain fees/delays. It's like pre-funding a tab at a bar.

**Non-Kubernetes Equivalent:**

```bash
lncli --rpcserver=localhost:10001 --network=simnet openchannel --node_key=<bob_identity_pubkey> --local_amt=1000000
```

---

### Step 13: Include funding transaction in block

**Reference to Original:**

```powershell
kubectl exec -it <btcd-pod-name> -- /start-btcctl.sh generate 3
```

**Explanation:** Mines blocks to confirm the funding tx. Why? Bitcoin requires confirmations (usually 3-6) for safety—prevents double-spends.

**Non-Kubernetes Equivalent:**

```bash
btcctl --simnet --rpcuser=user --rpcpass=pass generate 3
```

---

### Step 14: Check that channel was opened

**Reference to Original:**

```bash
alice $ lncli --network=simnet listchannels
```

**Explanation:** Lists active channels. Why? Confirm the channel is live and ready for payments.

**Non-Kubernetes Equivalent:** Same, with `--rpcserver`.

---

### Step 15: Send payment from Alice to Bob

**Reference to Original:**

```bash
# Create invoice on Bob
bob $ lncli --network=simnet addinvoice --amt=10000

# Send payment from Alice (use the pay_req from Bob's invoice)
alice $ lncli --network=simnet sendpayment --pay_req=<encoded_invoice>
```

**Explanation:** Bob creates an invoice (a QR-code-like request for payment). Alice pays it off-chain via the channel. Why? This demonstrates LN's core feature: instant, low-fee payments. Invoices include amount and destination; payments update channel balances without blockchain.

**Non-Kubernetes Equivalent:** Same commands, with respective `--rpcserver` flags.

---

### Step 16: Check channel balances

**Reference to Original:**

```bash
alice $ lncli --network=simnet channelbalance
bob $ lncli --network=simnet channelbalance
```

**Explanation:** Shows how much each side can spend/receive in the channel. Why? After payment, Alice's side decreases by 10,000 sat, Bob's increases—verifies the transfer.

**Non-Kubernetes Equivalent:** Same, with `--rpcserver`.

---

### Step 17: Close the channel

**Reference to Original:**

```bash
# Get channel point from listchannels output
alice $ lncli --network=simnet listchannels

# Close channel (replace with actual values)
alice $ lncli --network=simnet closechannel --funding_txid=<funding_txid> --output_index=<output_index>
```

**Explanation:** Closes the channel, settling final balances on-chain. Why? Channels aren't forever; closing returns funds to wallets (minus fees). Use channel point (txid:index) to identify it.
Note that we never had to create an on-chain address for Bob. LND automatically creates addresses on-demand. Also Alices remaining funds are returned to a new address, not the one she used to open the channel (default behavior for privacy reasons).

**Non-Kubernetes Equivalent:** Same, with `--rpcserver`.

---

### Step 18: Include close transaction in block

**Reference to Original:** Similar to Step 13, generate 3 blocks.

**Explanation:** Confirms the close tx. Why? Ensures settlement is final on the blockchain.

**Non-Kubernetes Equivalent:** Same as Step 13.

---

### Step 19: Check final balances

**Reference to Original:**

```bash
alice $ lncli --network=simnet walletbalance
bob $ lncli --network=simnet walletbalance
```

**Explanation:** Shows on-chain balances after close. Why? Alice should have original funds minus 10,000 sat (plus fees), Bob plus 10,000 sat—proves the payment settled.

**Non-Kubernetes Equivalent:** Same, with `--rpcserver`.

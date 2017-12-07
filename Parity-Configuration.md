Parity configuration file is `/etc/parity/config.toml`

```
[parity]
# Auto-updates only to consensus/security updates.
auto_update = "critical"
# Blockchain and settings will be stored in /mnt/io.parity.ethereum.
base_path = "/mnt/io.parity.ethereum"
# Ropsten Test Network
# chain = "ropsten"

[footprint]
# Will keep up to 128 MB old state entries.
pruning_memory = 128
# Number of threads will vary dependning on the workload. Not guaranteed to be faster.
scale_verifiers = true

[ui]
# You will need to unlock accounts manually if Wallet is disabled.
disable = true

[network]
# Parity will maintain at most 100 peers.
max_peers = 100
# Specify a path to a file with peers' enodes to be always connected to.
reserved_peers = ["/mnt/io.parity.ethereum/reserved-peers.txt"]
# Disable serving light peers.
no_serve_light = true

[rpc]
#  JSON-RPC will be listening for connections on IP 0.0.0.0.
interface = "0.0.0.0"
# Allows Cross-Origin Requests from domain '*'.
cors = "*"
# Only selected APIs will be exposed over this interface.
apis = ["web3", "eth", "net", "parity"]

[mining]
# Prepare a block to seal even when there are no miners connected.
force_sealing = true
# New pending block will be created for all transactions (both local and external).
reseal_on_txs = "all"
# New pending block will be created only once per 10 milliseconds.
reseal_min_period = 10

[websockets]
# UI won't work and WebSockets server will be not available.
disable = true

[ipc]
# You won't be able to use IPC to interact with Parity.
disable = true

[secretstore]
# You won't be able to encrypt and decrypt secrets.
disable = true

[ipfs]
# You won't be able to hash-query blockchain data.
disable = true

[dapps]
# You won't be able to access any web Dapps.
disable = true
```

Pay attention to the following:

---
```
base_path = "/mnt/io.parity.ethereum"
```
By default, the base path will be `~/.local/share/io.parity.ethereum`. However, you might need to move it to another location (as above), where your mount point is.

---
```
# Ropsten Test Network
# chain = "ropsten"
```
Uncomment this to work on Ropsten network

---
```
reserved_peers = ["/mnt/io.parity.ethereum/reserved-peers.txt"]
```
You will also need to [configure the reserved peers](reserved-peers-configuration).

---
```
# Only selected APIs will be exposed over this interface.
apis = ["web3", "eth", "net", "parity"]
```
*Beware not to expose other APIs that can be exploited.*

---
```
[mining]
# Prepare a block to seal even when there are no miners connected.
force_sealing = true
# New pending block will be created for all transactions (both local and external).
reseal_on_txs = "all"
# New pending block will be created only once per 10 milliseconds.
reseal_min_period = 10
```
Though we are not mining, this makes sure the node will execute all transactions right when they are received, so transactions in `pending` status will appear almost immediately.

**More info on Parity configuration is [here](https://github.com/paritytech/parity/wiki/Configuring-Parity).**

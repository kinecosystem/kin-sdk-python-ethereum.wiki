1. Grab [the latest release](https://github.com/paritytech/parity/releases) for your platform. The SDK was tested with [Parity 1.8.3-beta for Linux x86_64](https://parity-downloads-mirror.parity.io/v1.8.3/x86_64-unknown-linux-gnu/parity_1.8.3_amd64.deb)

2. Install the release:
```bash
$ sudo dpkg -i parity_1.8.3_amd64.deb
```
This will install Parity executable as `/usr/bin/parity`. Check that this is the correct version:
```bash
$ parity -v
Parity
  version Parity/v1.8.3-beta-b49c44a-20171114/x86_64-linux-gnu/rustc1.21.0
....
```
 
3. Create a [systemd service file](parity-systemd-service-file)

4. Create a [configuration file](parity-configuration)

5. Enable the service to start on boot:
```
systemctl enable parity.service
```

6. Start the node:
```bash
$ sudo systemctl start parity
```

7. Check the node logs:
```bash
$ journalctl -f -u parity
```

8. As you add more nodes, you will need to [add them to your reserved peers list](Reserved-Peers-Configuration) and restart the service:
```bash
$ sudo servicectl restart parity
```

9. Check the node status:
```bash
$ curl -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}' http://<node IP>:8545
```
If the node is still syncing, you will see something like the following:
`{"jsonrpc":"2.0","result":{"currentBlock":"0x402b67","highestBlock":"0x479203","startingBlock":"0x0","warpChunksAmount":null,"warpChunksProcessed":null},"id":1}`

If the node is synced, the result will be:
`{"jsonrpc":"2.0","result": false}`

# Useful stuff

### Access BEAM IPFS node using standard IPFS cli tool

1. Start wallet api
2. Install go-ipfs
3. Create beam-ipfs bash script (do not forget to change your paths)

```bash
#/bin/bash
export IPFS_PATH=/home/ubuntu/beam-api/ipfs-repo/
# uncomment the following line if you're using private IPFS network
# export LIBP2P_FORCE_PNET=1
/home/ubuntu/go-ipfs-node/ipfs "$@"
```

4. Make it executable 

```bash
chmod  +x ./beam_ipfs
```

5. Execute usual ipfs commands via the script

```bash
./beam-ipfs swarm peers
```

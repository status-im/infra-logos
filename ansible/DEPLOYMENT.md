# Deployment

## Delivery

Two-phase deploy. Bootstrap list needs peer IDs from running nodes.

1. Deploy all nodes
2. Collect peer IDs from delivery debug API, populate `logos_node_delivery_kad_bootstrap_nodes` in group vars with `/dns4/<hostname>/tcp/30303/p2p/<peerID>` entries
3. Redeploy

## Storage

Storage keys in Vault must have libp2p protobuf header `08021220` prepended to the raw 32-byte hex key

1. Deploy all nodes 
2. Collect first node (`storage-01.do-ams3.logos.dev`) info from Consul (`logos-node-storage` service metadata), populate `logos_node_storage_bootstrap_nodes`, `logos_node_storage_dht_mix_proxy`, and `logos_node_storage_mix_pool_relays` in group vars
3. Redeploy

## Blockchain

Currently disabled due to upstream bug.

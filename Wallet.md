# Overview

bmw_wallet is a rewrite of the grin-wallet for BitcoinMW. The reason for the re-write is largely due to the fact that grin-wallet supports the interactive transaction model of Grin and since BitcoinMW supports Non-Interactive transactions exclusively, much of the grin-wallet code is not applicable to BitcoinMW. Some of the grin-wallet code was used like the node client, seed.rs, and some code was used as reference, but most of the rest of it was written from scratch. Additionally, much of the architecture of the grin-wallet was kept. So, there is still a controller, libwallet, impls, api, util, and config crate for instance.

# Setup/Build/Running

To setup bmw_wallet, first you will need a full node. See the [full node](https://github.com/bitcoinmw/docs/wiki/Node)
wiki for details.

Once the full node is running, you can either download the bmw_wallet binary from the [release page](https://github.com/bitcoinmw/bmw_wallet/releases), or you can build it yourself. To build, make sure you have all the prerequisites listed for the node, then run the following commands:

```
# git checkout https://github.com/bitcoinmw/bmw_wallet.git
# cd bmw_wallet
# cargo build --release
```
As with the node, you'll end up with a binary in `./target/release/bmw-wallet`

# Configuration

# Logging

# APIs

# Tests

# Build Pipeline

# Todo


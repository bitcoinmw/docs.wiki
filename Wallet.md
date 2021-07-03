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

It is recommended that you add bmw-wallet to your PATH for ease of use.

To see, all of the bmw-wallet commands, run the following:

```
# bmw-wallet help
```

There should be sufficient documentation via the help messages to use the commands. Before running any other commands, you must use the 'init' command to initialize your wallet.

# Configuration

At the moment, the file based configuration is very simple. There are only three parameters:

1.) chain_type - Mainnet or Testnet

2.) node - the uri of the full node. The default for testnet is http://127.0.0.1:13413, mainnet is http://127.0.0.1:3413.

3.) node_api_secret_path - the location of the node api secret to use. If your node is not configured to use an API secret, comment this line out.

# Logging

bmw_wallet does not currently have logging. This is one of the next tasks that will be worked on.

# APIs

bmw_wallet does not currently have APIs. This is one of the next tasks that will be worked on.

# Tests

There are currently very few tests in bmw-wallet. This is one of the next tasks that will be worked on.

# Build Pipeline

The build pipeline for bmw_wallet can be found [here](https://dev.azure.com/bitcoinmw/bitcoinmw/_build). The build pipeline will run all tests on all three platforms and it is required that you check that your pull request passes all tests.

# TODO

As mentioned in the previous sections APIs, logging, and tests are high priority. Also, there are a few wallet commands not implemented: api, cli, export_proof, invoice, pay, and verify_proof all need to be implemented.

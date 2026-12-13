<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullychain.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/arbitrum-token-bridge-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/arbitrum-token-bridge-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/arbitrum-token-bridge-dark.svg">
    <img alt="Gully Chain: arbitrum-token-bridge. Canonical bridge: deposit and withdraw. The bridge UI for moving funds between Gully Chain and its parent chain." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/arbitrum-token-bridge-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-dark.svg"><img alt="Website: gullychain.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-dark.svg"><img alt="Docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-light.svg" height="40"></picture></a>
  <a href="https://testnet.gullyscan.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-dark.svg"><img alt="Gully Chain Testnet explorer" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-light.svg" height="40"></picture></a>
  <a href="https://x.com/Gully_Chain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-dark.svg"><img alt="Gully Chain on X" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-light.svg" height="40"></picture></a>
  <a href="https://t.me/GullyChain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-dark.svg"><img alt="Gully Chain news on Telegram" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-light.svg" height="40"></picture></a>
  <a href="https://discord.com/invite/tY2ErsNNBp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-dark.svg"><img alt="Gully Chain on Discord" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-light.svg" height="40"></picture></a>
</p>

<p align="center"><sub>A Gully Chain fork of <a href="https://github.com/OffchainLabs/arbitrum-token-bridge">OffchainLabs/arbitrum-token-bridge</a>, maintained by <a href="https://gullylabs.xyz">Gully Labs</a>. Used under its Apache-2.0 licence; the upstream LICENSE, copyright and attribution notices are kept unchanged. The upstream README follows below as published. Not affiliated with or endorsed by OffchainLabs.</sub></p>

---
<!-- gully-header:end -->

# [Arbitrum Token Bridge](https://bridge.arbitrum.io/)

### The canonical token-bridge of [Arbitrum](https://arbitrum.io/)

Are you a developer looking to explore the Arbitrum token bridge and its underlying technology? Then you've come to the right place! We'll walk you through the steps to run the Arbitrum token bridge website locally on your machine.

<br />

Offchain Labs ❤️ Open-source

Interested in contributing to this repo? We welcome your contribution.
[Check out the contribution guidelines and instructions here](CONTRIBUTING.md).

<br />

---

<br />

## Prerequisites for running the code

- Install [Node.js](https://nodejs.org/en/download/) for your platform
- Install [Node Version Manager (nvm)](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) to setup the correct Node version for the project.
- Install [VS Code](https://code.visualstudio.com/download) for your platform
- Install [Yarn (version 1)](https://classic.yarnpkg.com) - Package manager

- Within VS Code, we use a some tools to automate things (e.g. code formatting), maintain consistency and reduce noise for code reviews. For the optimal development experience, install the following tools:

  - [Prettier](https://prettier.io) - Automatic code formatting
    - Find Prettier integration for your code editor [here](https://prettier.io/docs/en/editors.html)
  - [EditorConfig](https://editorconfig.org) - Automatic file formatting
    - Find EditorConfig integration for your code editor [here](https://editorconfig.org/#download)
  - [ESLint](https://eslint.org) - Static analysis for JavaScript
    - Find ESLint integration for your code editor [here](https://eslint.org/docs/latest/user-guide/integrations#editors)

<br />

---

<br />

## Steps to run the code locally

1. Clone the Arbitrum token bridge repository from Github onto your local machine

   ```bash
   $ git clone https://github.com/OffchainLabs/arb-token-bridge
   ```

2. Use the Node version as per project settings to avoid any errors before project installation.

   ```bash
   $ nvm use
   ```

3. Install dependencies in all packages using yarn.

   ```bash
   $ yarn
   ```

4. Set env vars:

   1. Copy the existing env.local.sample file present.

      ```bash
      $ cp ./packages/app/.env.local.sample  ./packages/app/.env
      ```

   2. In `.env` created, add `NEXT_PUBLIC_INFURA_KEY=my-infura-key`

   3. (Optional) If you want to use a different RPC provider or your own RPC, please see [RPC Configuration](./packages/arb-token-bridge-ui/docs/rpc-configuration.md).

   4. Set `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` to your WalletConnect project ID. You can create a new project on the [WalletConnect dashboard](https://cloud.walletconnect.com/app).

5. Build the project and internal packages

   ```bash
   $ yarn build
   ```

6. Finally, running the project

   1. (back in root dir:)

      ```bash
      $ yarn dev
      ```

   2. Visit `http://localhost:3000/`

<br />

---

<br />

## Testing changes

It is important for any code change to pass both unit and end-to-end tests. This is generally done before raising the PR to ensure it doesn't break any existing feature.

<br />

### Run Unit Tests

1. Run the token bridge UI locally on `http://localhost:3000/`
2. Run the tests
   ```bash
   $ yarn test:ci
   ```

<br />

### Run End-to-End (E2E) Tests

1. Set up the Nitro test node

   1. First, make sure you have installed Chromium version 128 on your local machine. This is the latest version that works with our e2e setup.

   2. Make sure you have a Nitro test node running. Follow the instructions [here](https://docs.arbitrum.io/node-running/how-tos/local-dev-node).

      Use the following command to run your test nodes locally for our tests. You may omit `--l3node --l3-token-bridge` if you don't intend on testing Orbit chains.

      ```bash
      ./test-node.bash --init --no-simple --tokenbridge --l3node --l3-token-bridge
      ```

      To run with a custom fee token also include the following flags:

      ```bash
      --l3-fee-token --l3-fee-token-decimals 18
      ```

   3. When the Nitro test-node is up and running you should see logs like `sequencer_1` and `staker-unsafe_1` in the terminal. This can take up to 10 minutes.

2. At the root of the token bridge UI:

   1. Run:

   ```bash
   $ cp ./packages/arb-token-bridge-ui/.e2e.env.sample ./packages/arb-token-bridge-ui/.e2e.env
   ```

   2. In the newly created file, `.e2e.env`, update your `NEXT_PUBLIC_INFURA_KEY` and `PRIVATE_KEY_USER`

3. Run the token bridge UI locally on `http://localhost:3000/` with:

   ```bash
   $ yarn dev
   ```

4. Run e2e tests

   ```bash
   $ yarn test:e2e
   ```

5. If you would like to run CCTP tests, run

   ```bash
   $ yarn test:e2e:cctp
   ```

6. For Orbit tests, run

   ```bash
   $ yarn test:e2e:orbit
   ```

Read more about the test setup [here](/packages/arb-token-bridge-ui/tests/e2e/README.md).

<br />

---

<br />


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->

# Web3 Learning

Web3 开发学习记录。从 Solidity 基础到 DApp 全栈开发、DeFi 协议实现。

## 学习内容

| 阶段 | 主题 | 内容 |
|------|------|------|
| Solidity 30 Days | 每日一合约 | 30 天从 ClickCounter 到 DEX，保持编码手感 |
| 01 | Blockchain Basics | POW 模拟、区块结构、合约部署 |
| 02 | Solidity Basics | Bank/BigBank 合约、ABI 编解码、call/delegatecall |
| 03 | Tokens & Foundry | ERC20、ERC721、NFT Marketplace、Foundry 工具链 |
| 04 | DApp Frontend | 前端交互、钱包集成、签名授权 |
| 05 | EVM Deep Dive | 存储布局、Gas 优化、代理模式、可升级合约 |
| 06 | Contract Security | 安全审计、Damn Vulnerable DeFi 挑战 |
| 07 | DeFi Protocols | Uniswap、借贷、稳定币、AMM、闪电贷 |
| 08 | Governance & Data | DAO 治理、TheGraph、链上数据分析 |
| 09 | Infra & L2 | L2 扩容、OP Stack、EIP-7702 |
| 10 | Solana | Solana 开发、Anchor 框架 |
| Projects | Portfolio | 作品集级项目：DAO、Bonding Curve、生产级 DEX |

## 目录结构

```
├── solidity-30days/              # 30 Days of Solidity（Foundry 项目）
│
├── 01-blockchain-basics/         # POW 模拟、合约部署
│   ├── pow-simulation/
│   ├── first-contract/
│   └── block-simulation/
│
├── 02-solidity-basics/           # Solidity 基础语法
│   ├── bank-contract/
│   ├── big-bank/
│   ├── abi-encoding/
│   ├── call-delegatecall/
│   └── crowdfunding/
│
├── 03-tokens-and-foundry/        # Token 标准 + Foundry
│   ├── erc20-token/
│   ├── token-bank/
│   ├── erc721-nft/
│   ├── nft-marketplace/
│   ├── foundry-basics/
│   ├── foundry-deploy/
│   ├── foundry-test-bank/
│   ├── foundry-advanced-test/
│   ├── sre-tokenization/
│   └── sre-token-vendor/
│
├── 04-dapp-frontend/             # DApp 前端开发
│   ├── tokenbank-ui/
│   ├── nft-event-listener/
│   ├── cli-wallet/
│   ├── multisig-wallet/
│   ├── appkit-login/
│   ├── eip712-permit/
│   ├── permit2-auth/
│   └── erc20-indexer/
│
├── 05-evm-deep-dive/             # EVM 底层
│   ├── minimal-proxy-factory/
│   ├── storage-layout/
│   ├── read-private-var/
│   ├── gas-optimize-nftmarket/
│   ├── upgradeable-nftmarket/
│   ├── storage-upgrade/
│   └── sre-dex/
│
├── 06-contract-security/         # 合约安全
│   ├── vault-challenge/
│   ├── chainlink-automation/
│   ├── sre-oracles/
│   ├── dvd-unstoppable/
│   ├── dvd-naive-receiver/
│   ├── dvd-truster/
│   └── dvd-side-entrance/
│
├── 07-defi-protocols/            # DeFi 协议
│   ├── vesting/
│   ├── uniswap-v2/
│   ├── launchpad/
│   ├── twap/
│   ├── flash-swap/
│   ├── staking-mining/
│   ├── deflationary-token/
│   ├── leverage-dex/
│   ├── call-option/
│   ├── vote-governance/
│   ├── flashbot/
│   ├── dvd-rewarder-to-freerider/
│   ├── sre-lending/
│   └── sre-stablecoins/
│
├── 08-governance-data/
├── 09-infra-l2/
├── 10-solana/
│
└── projects/                     # 作品集
    ├── token-weighted-dao/
    ├── bonding-curve-launch/
    └── dex-upgrade/
```

## 练习来源

- [DeCert](https://decert.me/) — 登链社区在线练习
- [Speed Run Ethereum](https://speedrunethereum.com/) — 以太坊全栈实战
- [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/) — DeFi 安全攻防

# NanoSwap BSC Mainnet ABI Registry

Canonical, read-only deployment metadata recovered from NanoSwap Run #621. Network: BNB Smart Chain Mainnet (chainId 56).

## Canonical files
- bsc-mainnet/deployedAddresses.json — recovered deployment manifest, including 27 NanoSwap deployments, 8 pair references, constructor arguments, creation transaction hashes, and recovery metadata.
- bsc-mainnet/abi.json — combined contract ABI bundle.
- bsc-mainnet/verification-status.json — polled Sourcify v2 job results.
- bsc-mainnet/contracts-and-pairs.json — concise address inventory.
- registries/global-aggregator-registry.json and registries/global-listing-registry.json — integration registry configuration.
- providers/*.template.json — per-provider configuration templates.

## Verification semantics
All 27 NanoSwap contract jobs completed with Sourcify v2 exact_match for creation and runtime bytecode. The eight pair addresses are recorded separately; Run #621 did not submit them to Sourcify. Four are NanoSwap-factory pairs and four are external PancakeSwap/Biswap pair references. Do not label the pair references as Sourcify-verified based on this run.

## $NANO discovery metadata
- Name: NanoToken
- Symbol: NANO
- Network: BNB Smart Chain (56)
- Contract: 0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- Website: https://nanoswapp.netlify.app
- NanoSwap Router: 0xBFF6a9b960ca821f79379747eB3c8B0A12F3D386
- NanoSwap Factory: 0x654A6999869CeF78Ab903A934FCEAC7D43f993eB
- Primary NanoSwap pair: 0x738d1Dc5950bFa4602d384d7702e092D98a1afc5 (NANO/WBNB)

## Listing / indexing notes
DexScreener and GeckoTerminal generally index supported DEX pools after liquidity and on-chain trades exist; use their token-info workflows for project metadata. GoPlus is a security data provider, not a token-listing exchange. 1inch, ParaSwap, KyberSwap and OKX DEX aggregation require their own token/route eligibility and liquidity support; registry entries are integration metadata, not proof that those providers have enabled NanoSwap routes.

## Provider links
- DexScreener token listing guide: https://docs.dexscreener.com/token-listing
- DexScreener Enhanced Token Info: https://marketplace.dexscreener.com/
- Ave.ai: https://pro.ave.ai/launch
- GeckoTerminal token info: https://www.geckoterminal.com/update-token-info
- GoPlus token security: https://console.gopluslabs.io/token-security
- 1inch BNB Chain token search: https://1inch.com/tokens/network/bsc
- 1inch API docs: https://portal.1inch.dev/documentation/
- ParaSwap docs: https://developers.paraswap.network/
- KyberSwap docs: https://docs.kyberswap.com/
- OKX listing application: https://www.okx.com/token-listing-apply
- OKX DEX API docs: https://web3.okx.com/build/dev-docs/dex-api/dex-introduction

## API lookups
- DexScreener: GET https://api.dexscreener.com/token-pairs/v1/bsc/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- GeckoTerminal: GET https://api.geckoterminal.com/api/v2/networks/bsc/tokens/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4/pools
- GoPlus: GET https://api.gopluslabs.io/api/v1/token_security/56?contract_addresses=0x3ae1c22ccf1d572b51610714f2050e2adeab30e4

## Security
Never commit API keys. All provider credentials remain server-side. Verify token address and chain ID independently before using any listing or swap UI.

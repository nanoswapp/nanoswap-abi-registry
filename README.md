# NanoSwap BSC Mainnet ABI Registry

Public, read-only deployment metadata recovered from NanoSwap GitHub Actions Run #621.

- Network: BNB Smart Chain Mainnet
- Chain ID: 56
- Source run: https://github.com/nanoswapp/nanoswap-ecosystem/actions/runs/53139732353
- Recovery commit: 947babd20a3a15e2ae85652cc4f8910ac4c47727

## Files
- bsc-mainnet/deployedAddresses.json — canonical recovered deployment manifest, 27 NanoSwap contracts, 8 pair references, constructor arguments and creation transaction hashes.
- bsc-mainnet/abi.json — combined ABI bundle.
- bsc-mainnet/verification-status.json — polled Sourcify v2 job outcomes.
- bsc-mainnet/contracts-and-pairs.json — concise address inventory.
- bsc-mainnet/listing-payload.json — reusable listing metadata payload.
- bsc-mainnet/launchpad-economics.json — current launchpad/token parameters read from the verified source.
- registries/global-aggregator-registry.json — aggregator integration metadata.
- registries/global-listing-registry.json — market indexer/security metadata.
- providers/*.template.json — per-provider templates.

## Sourcify verification
All 27 NanoSwap contract jobs completed with exact_match, including exact creation and runtime bytecode matches. The eight pair addresses are recorded separately; Run #621 did not submit them to Sourcify. Four are NanoSwap-factory pairs and four are external PancakeSwap/Biswap references.

## Token metadata
- Name: NanoSwap
- Symbol: NANO
- Chain: BNB Smart Chain (56)
- Decimals: 18
- Contract: 0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- Website: https://nanoswapp.netlify.app
- NanoSwap router: 0xBFF6a9b960ca821f79379747eB3c8B0A12F3D386
- NanoSwap factory: 0x654A6999869CeF78Ab903A934FCEAC7D43f993eB
- Primary NANO/WBNB pair: 0x738d1Dc5950bFa4602d384d7702e092D98a1afc5

## Verified launchpad parameters
The current verified NanoLaunchpad source defines 500 total promo launches, at most two per creator, zero initial buy required for promo launches, zero curve fee for those promo launches, a $10 minimum developer initial buy for non-promo launches, a 0.25% normal curve fee, a $50 migration fee, and a 24 BNB graduation reserve target. The NanoToken source defines an 0.8% DEX tax.

Important: the current NanoBondingCurve source does not define a fixed 80%/20% curve-to-DEX split or a $2-$10 USD auto-seed band. At graduation it deducts the migration fee and distributes remaining BNB/token inventory equally across selected DEX adapters. Do not claim the 80/20 or $2-$10 behavior is live unless separately deployed and verified.

## Provider links
- DexScreener listing guide: https://docs.dexscreener.com/token-listing
- DexScreener Enhanced Token Info: https://marketplace.dexscreener.com/
- Ave.ai API: https://docs.ave.ai/reference/api-reference/v2
- Ave.ai Token Finder: https://doc.ave.ai/tutorial/ave.ai-token-finder
- GeckoTerminal token info: https://www.geckoterminal.com/update-token-info
- GoPlus token security: https://console.gopluslabs.io/token-security
- 1inch BNB Chain tokens: https://1inch.com/tokens/network/bsc
- 1inch API: https://portal.1inch.dev/documentation/
- ParaSwap docs: https://developers.paraswap.network/
- KyberSwap supported networks: https://docs.kyberswap.com/getting-started/supported-exchanges-and-networks
- OKX token listing: https://www.okx.com/token-listing-apply
- OKX DEX API: https://web3.okx.com/build/dev-docs/dex-api/dex-introduction

## API lookup examples
- DexScreener: GET https://api.dexscreener.com/token-pairs/v1/bsc/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- GeckoTerminal: GET https://api.geckoterminal.com/api/v2/networks/bsc/tokens/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4/pools
- Ave.ai: GET https://prod.ave-api.com/v2/tokens?keyword=0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4 with X-API-KEY header
- GoPlus: GET https://api.gopluslabs.io/api/v1/token_security/56?contract_addresses=0x3ae1c22ccf1d572b51610714f2050e2adeab30e4

## Security
Never commit API keys. Keep credentials server-side. Verify contract address and chain ID before using token or swap interfaces. Listing and aggregator eligibility remain provider-controlled.

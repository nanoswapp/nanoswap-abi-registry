# NanoSwap BSC Mainnet ABI Registry

Public, read-only deployment metadata recovered from NanoSwap GitHub Actions Run #621.

- Network: BNB Smart Chain Mainnet
- Chain ID: 56
- Source run: https://github.com/nanoswapp/nanoswap-ecosystem/actions/runs/53139732353
- Recovery commit: 947babd20a3a15e2ae85652cc4f8910ac4c47727

## Files

- bsc-mainnet/deployedAddresses.json — canonical recovered deployment manifest, 27 NanoSwap contract deployments, 8 pair references, constructor arguments and creation transaction hashes.
- bsc-mainnet/abi.json — combined ABI bundle.
- bsc-mainnet/verification-status.json — 27 polled Sourcify v2 job outcomes.
- bsc-mainnet/contracts-and-pairs.json — concise address inventory.
- bsc-mainnet/listing-payload.json — reusable listing metadata payload.
- registries/global-aggregator-registry.json — 1inch, ParaSwap, KyberSwap and OKX DEX adapter integration metadata.
- registries/global-listing-registry.json — DexScreener, Ave.ai, GeckoTerminal and GoPlus metadata.
- providers/*.template.json — per-provider integration templates.

## Sourcify status

All 27 NanoSwap contract verification jobs completed with exact_match, including exact creation and runtime bytecode matches. The eight pair addresses are tracked separately; Run #621 did not submit pair addresses to Sourcify. Four pairs are NanoSwap-factory pairs and four are external PancakeSwap/Biswap references. Do not describe those eight pair addresses as Sourcify-verified from this run.

## $NANO metadata

- Token name: NanoSwap
- Symbol: NANO
- Chain: BNB Smart Chain (56)
- Decimals: 18
- Contract: 0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- Website: https://nanoswapp.netlify.app
- Treasury: 0x77C55F3366Ec2042a5F2971A2B0f027508E11164
- NanoSwap Factory: 0x654A6999869CeF78Ab903A934FCEAC7D43f993eB
- NanoSwap Router: 0xBFF6a9b960ca821f79379747eB3c8B0A12F3D386
- NanoLaunchpad: 0xCC541b50B5525e0f2399679CAEAA41B44aAaf4EB
- Migration Controller: 0xD4A54b0077b7e77e8B485d1b33D6bA272eb8Fc1B
- Primary NanoSwap NANO/WBNB pair: 0x738d1Dc5950bFa4602d384d7702e092D98a1afc5

## Indexing and provider notes

DexScreener indexes a token automatically after it is in a supported liquidity pool and has at least one transaction. Enhanced Token Info is the manual project metadata route.
GeckoTerminal detects tokens traded on supported DEXs; use the token-info update form for logo and social metadata.
Ave.ai supports token search by symbol or contract address using its v2 API; an API key is required. Its token finder documentation also supports BSC contract lookup.
GoPlus is a token-security data provider, not a listing exchange.
1inch supports manual custom-token import by contract address; that does not itself guarantee global token-list inclusion or routing.
ParaSwap, KyberSwap and OKX DEX route eligibility depends on their supported chains, token handling, and available liquidity. Registry entries are integration metadata, not confirmation that an aggregator has enabled a NanoSwap route.

## Official provider links

- DexScreener token listing guide: https://docs.dexscreener.com/token-listing
- DexScreener Enhanced Token Info: https://marketplace.dexscreener.com/
- Ave.ai v2 API docs: https://docs.ave.ai/reference/api-reference/v2
- Ave.ai Token Finder: https://doc.ave.ai/tutorial/ave.ai-token-finder
- GeckoTerminal token info: https://www.geckoterminal.com/update-token-info
- GeckoTerminal update guide: https://support.coingecko.com/articles/8763920020-how-do-i-update-token-information-on-geckoterminal
- GoPlus token security: https://console.gopluslabs.io/token-security
- 1inch BNB Chain tokens: https://1inch.com/tokens/network/bsc
- 1inch custom token guide: https://help.1inch.com/en/articles/9067364-how-to-add-or-remove-any-custom-token
- 1inch API docs: https://portal.1inch.dev/documentation/
- ParaSwap docs: https://developers.paraswap.network/
- KyberSwap supported networks: https://docs.kyberswap.com/getting-started/supported-exchanges-and-networks
- OKX token listing application: https://www.okx.com/token-listing-apply
- OKX DEX API docs: https://web3.okx.com/build/dev-docs/dex-api/dex-introduction

## API lookup examples

- DexScreener: GET https://api.dexscreener.com/token-pairs/v1/bsc/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4
- GeckoTerminal: GET https://api.geckoterminal.com/api/v2/networks/bsc/tokens/0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4/pools
- Ave.ai: GET https://prod.ave-api.com/v2/tokens?keyword=0x3AE1c22CCf1d572b51610714F2050e2ADeab30E4 with X-API-KEY header
- GoPlus: GET https://api.gopluslabs.io/api/v1/token_security/56?contract_addresses=0x3ae1c22ccf1d572b51610714f2050e2adeab30e4

## Security

Never commit provider API keys. Keep credentials server-side. Verify token address and chain ID independently before interacting with any token or swap UI. Listing and route approval are controlled by each provider and are not guaranteed by this repository.

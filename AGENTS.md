# op-hook (OpSwap)

**Legacy.** OpSwap is a Uniswap v4 hook from the Uniswap Hook Incubator (lababidi/op-hook, Scaffold-ETH 2 monorepo).
It swaps USDC for Greek option tokens: `_beforeSwap` prices the option with on-chain Black-Scholes off a Uniswap v3 spot
pool and mints options from the hook's collateral. It targets the pre-v1.3 Greek option interface
(`contracts/IOptionToken.sol`), not the v1.3 Factory. Use `~/_greek/AGENTS.md` and `contracts/` for current Greek code,
and ask before porting anything from here.

## Layout

- `packages/foundry/`: `contracts/OpHook.sol` (hook), `OptionPrice.sol` (Black-Scholes), `OptionPoolVault.sol`
  (unfinished ERC4626 vault, see `contracts/todo.md`), `ConstantsMainnet.sol` / `ConstantsUnichain.sol`.
- `packages/nextjs/`: Scaffold-ETH UI; `app/opswap/` is the swap page, `contracts/deployedContracts.ts` holds addresses.
- `packages/opswap/`: separate create-wagmi Next.js app.

## Build and test

```bash
git submodule update --init --recursive   # universal-router, v2/v3-core, v4-periphery are empty until this runs
cd packages/foundry && forge test         # root `yarn test` runs the same
```

- Every suite forks: `OptionPrice.t.sol` and `OpHook.t.sol` fork Ethereum at block 23359458, `OpHookUni*.t.sol` fork
  Unichain at block 27503100. The RPC URLs are hardcoded public endpoints in the tests, so moving them to Alchemy means
  editing the tests.
- The default profile is via_ir with 44,444,444 optimizer runs, so compiles are slow; profile `debug` drops via_ir.
- `TESTING.md`, `script/RunForkTests.sh` and `script/TestBothApproaches.sh` name test contracts that no longer exist
  (`OpHookFork.t.sol`, `OpHookReal.t.sol`). Trust `test/`.

## Deployed hook (Unichain, 130)

`OpHook` at `0x8C30f089Ee553a74B42cC884777Cb74E595688a8` (has code, checked 2026-11-26). Its `owner()` is the CREATE2
deployer `0x4e59b44847b379578588920cA78FbF26c0B4956C`, so nobody can call `onlyOwner` functions such as `addCash`.
`initPool` is permissionless. The option tokens the tests use expired 2025-09-26.

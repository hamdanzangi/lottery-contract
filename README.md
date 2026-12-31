# Lottery smart contract

A lottery written in Solidity, made in the Remix editor. The contract is [`contracts/Lottery.sol`](contracts/Lottery.sol).

## How it works

1. The account that deploys the contract is the manager.
2. A player joins by sending exactly 1 ETH to the contract.
3. Once there are at least 3 entries, the manager can call `selectWinner()`. The whole balance goes to the winner and the next round starts.

## Try it

Open [Remix](https://remix.ethereum.org), add `Lottery.sol`, compile it with Solidity 0.8.20 or later, and deploy it on the "Remix VM" test network.

## Limits

This is a learning project, so do not use it with real money. The random number comes from block data, which a validator can influence. A real lottery needs a source such as Chainlink VRF.

The other contracts, scripts and tests in this repository are the examples that come with Remix.

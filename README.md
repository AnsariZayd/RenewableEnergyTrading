# Renewable energy trading prototype

How would a seller list a quantity of energy at a unit price, and how would a buyer know whether that offer was still available? This project explores that question with a browser interface and a Solidity contract.

**Start with the [trade screen](trade.html) and the [contract](EnergyTrading.sol).** The screen can display sample listings without a wallet. The contract separately models the transition from an open offer to a fulfilled trade.

> Use the preview with dummy values and no connected wallet. The **BUY** button can request a direct transfer through a wallet provider. Skip it during the preview. This prototype is unsuitable for real funds or energy settlement.

## Preview a listing

Clone the repository and start a static server with Python 3.

```sh
git clone https://github.com/AnsariZayd/RenewableEnergyTrading.git
cd RenewableEnergyTrading
python -m http.server 8000 --bind 127.0.0.1
```

Open [trade.html](http://127.0.0.1:8000/trade.html) in a browser without a wallet extension. The page loads Web3.js 1.5.2 from jsDelivr, so the preview needs internet access. No login, blockchain deployment or real address is needed for the listing exercise.

1. Leave one field blank and try to create a trade. The page should ask for all three fields and leave the table unchanged.
2. Enter `demo-seller` as the seller, `25` as the amount and `4` as the unit price. Create the listing.
3. Check **Open Trades** for the new row. It should have a generated ID, no buyer and a fulfillment status of **No**. The form should clear.
4. Reload the page. The example row disappears because the browser kept it in the page only.

## How the pieces fit

| Component | Responsibility |
| --- | --- |
| [trade.html](trade.html) | Provides the listing form and the Open Trades and My Trades tables. |
| [script3.js](script3.js) | Reads form inputs, generates a timestamp ID and appends the listing to the page. Also contains the separate wallet and lookup functions. |
| [script4.js](script4.js) | Supplies the contract interface and configured address used by the page. |
| [EnergyTrading.sol](EnergyTrading.sol) | Stores trades by sequential ID, checks the buyer’s proposed amount and price, and emits creation and fulfillment events. |

## Contract walkthrough

In a fresh, isolated local test environment, the first call to `createTrade` with a nonzero test seller, amount 25 and unit price 4 assigns ID 0. A call to `getTrade(0)` returns an empty buyer address and an open trade. A matching `buyTrade` with a nonzero test buyer records the buyer and marks the trade fulfilled.

For a contract test, check that a different amount or price is rejected, that a matching offer succeeds, and that a second purchase of the same ID is rejected. These are expected results from the source code. This repository has no automated contract test suite.

## Integration limits

- The browser's `createTrade()` adds a row locally. It does not call the contract's `createTrade` or use its ID.
- The browser's **BUY** handler calls `web3.eth.sendTransaction` directly. It does not call `buyTrade`. A wallet transfer and the contract's fulfillment state are separate operations.
- The checked-in [JSON artifact](EnergyTrading.json) lists `fulfillTrade`, while the current Solidity source defines `buyTrade`. Rebuild the interface from the current source before testing any integration. The bundled address and provider are environment-specific.
- The contract records quantities and prices. It does not verify physical energy delivery or settle payment.

Welcome to the SFTFinance wiki!

## What is SFTFinance ?

SFTFinance Is a minecraft server plug-in based on Bukkit/Spigot

Its features provide players and administrators with operations on the Ethereum blockchain and smart contracts

Tokens that allow interaction between original tokens and ERC20 standard tokens smart contracts.(Like Ether,USDT)

## SFTFinance Feature Module (Lastest)

- SFTFinance ERC-20 Wallet Core : The core functions of a wallet. (/wallet, /wallet keys, /wallet blockchain, /wallet gas)...

- SFTFinance Transfer System : The transfer to another wallet address functions.

- SFTFinance Exchange System : The exchange with server(CONSOLE) functions. (example, 1 ETH exchange 1 diamond_sword)

- SFTFinance Trade System : The players can trade each other functions.

## Commands

- /wallet - View your wallet address, balance.
- /wallet help - See the SFTFinance command help.
- /wallet help (page) - See the SFTFinance command help.
- /wallet version - View the current plugin version.
- /wallet blockchain - View details of the currently connected blockchain.
- /wallet keys - View your wallet mnemonics, keys, etc.
- /wallet create - Create a wallet (if you don't have one).
- /wallet gas - View default Gas limits, prices, etc.
- /wallet delete - Delete the current wallet.
- /wallet player (name) - View the specified player's wallet address, balance.
- /wallet exchange - View the currently active deals.
- /wallet exchange (transaction pair) - Transactions with the server. (The administrator needs to configure the transaction pair.)
- /wallet exchange (transaction pair) info - View this deal details.
- /wallet transfer (name) (address) (amount) - Sends the specified token to the destination address.
- /wallet transfer (name) (address) (amount) (gasprice) - Sends tokens to target addresses for specified gas prices.
- /wallet transfer (name) (address) (amount) (gasprice) (gaslimit) - Sends tokens to target addresses specifying gas prices and gas limits.
- /wallet approve (TokenType) (TargetAddress) (amount) - Access target address to approve your ERC20 token, please see info Solidity-Approve method.
- /wallet approve (TokenType) (TargetAddress) (amount) (gasprice) - Access target address to approve your ERC20 token for specified gas price.
- /wallet approve (TokenType) (TargetAddress) (amount) (gasprice) (gaslimit) - Access target address to approve your ERC20 token for specified gas price and gas limit.
- /wallet transferfrom (TokenType) (FromAddress) (TargetAddress) (amount) - Solidity-Transferfrom method.
- /wallet transferfrom (TokenType) (FromAddress) (TargetAddress) (amount) (gasprice) - Solidity-Transferfrom method.
- /wallet transferfrom (TokenType) (FromAddress) (TargetAddress) (amount) (gasprice) (gaslimit) - Solidity-Transferfrom method.
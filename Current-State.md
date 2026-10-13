# Architecture
Follows Representational State Transfer architecture. React UI makes HTTP requests to the FastAPI backend, which queries SQLite and returns JSON.

# Solana Wallet App Architecture

This diagram shows how the React frontend communicates with the FastAPI backend to retrieve wallet and token data.

```mermaid
flowchart TD
    A["Developer starts FastAPI :8000 and Vite :5173"]
    B["Browser loads React app"]
    C["React requests /api/tokens and /api/wallet"]
    D["Vite forwards requests to FastAPI<br/>Removes /api prefix"]
    E["FastAPI queries mock_solana_wallet.db<br/>for the fixed wallet"]
    F["FastAPI returns JSON"]
    G["React updates wallet address and token display"]

    A --> B --> C --> D --> E --> F --> G
```


## Technology Stack

The frontend uses:
 - React 19 with typescript
 - Tailwind CSS 4
 - Served using Vite

The backend uses 
 - Python
 - FastAPI exposing API endpoints
 - reads portfolio data from mock_solana_wallet.db 

Vite runs on port 5173 and proxies /api requests to port 8000. This is a temporary decision to aid in testing. 

## API Endpoints:
- /api/wallet : fetches wallet address from mock_solana.db based on what address has been specified. Wallet is currently hardcoded, selecting different wallets is a feature still needing implementation. 
- /api/tokens : fetches symbol, name, balance, value in usd and change in price from a table view. Wallet address here is also hardcoded still.

### Sequence Diagrams

### Key entities: 
Wallet address and tokens within wallet are exposed by unique URLs; /wallet and /tokens. Data format for representation uses JSON. 
Client-Server Architecture; client sends request and API handles responses by accessing .db file.

![alt](https://github.com/syedhaque2/banking_web_app/blob/main/notes/getTokensDiagram.drawio.svg)
![alt](https://github.com/syedhaque2/banking_web_app/blob/main/notes/getWalletDiagram.drawio.svg)
![alt](https://github.com/syedhaque2/banking_web_app/blob/main/notes/postSendDiagram.drawio.svg)

All results are given as formats compatible with JSON objects.

## Database entity relationship

![alt](https://github.com/syedhaque2/banking_web_app/blob/main/notes/mermaid-diagram.png)

# Features

## Current

The frontend shows what wallet is being shown and what tokens are being held. Simple calculations take place in javascript that will determine the wallets value and total value of each token being held:
$$total=valueoftoken*amountoftoken$$

## Future

The app needs to allow different wallets to be accepted and then displayed:
Root word -> wallet access

Should allow transactions to take place, transaction window is already implemented into frontend:
Specify recipient address -> specify amount of SOL to be sent -> deduct gas fees -> update tables

Allow a user to also swap between wallets and have an option to display overall holdings. 
 
## In Progress

Adding backend and database functions for changes when transferring funds.

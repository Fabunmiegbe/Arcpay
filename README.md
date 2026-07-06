# Arc Pay

A single-file web app that lets a customer pay an invoice in USDC on Circle's Arc testnet, with the payment result logged to Firestore. No build tools, no frameworks, just one `index.html` file.

## Stack

- Plain HTML, CSS, and vanilla JavaScript
- Firebase (Firestore + Anonymous Auth) via CDN, loaded as ES modules
- ethers.js v6 via CDN for wallet connection and sending the USDC transfer
- Deploys as a static site on Vercel

## How it works

1. The customer connects their wallet (MetaMask or any injected EVM wallet).
2. The app checks the wallet's network and prompts a switch to Arc Testnet if needed, adding the network first if the wallet has never seen it.
3. The customer picks an unpaid invoice and taps Pay.
4. The app sends a USDC transfer to the fixed receiving wallet address.
5. Once the transaction is mined, the app writes a payment record to Firestore and marks the invoice as paid.
6. If the transaction fails or is rejected, the invoice stays unpaid and the customer sees a plain-language error.

## Configuration

All configuration lives in constants near the top of the `<script type="module">` block in `index.html`. Current values:

**Firebase project:** `arc-9a1e1`

**Arc Testnet**
| Setting | Value |
|---|---|
| Chain ID (decimal) | 5042002 |
| Chain ID (hex) | 0x4cef52 |
| RPC URL | https://rpc.testnet.arc.network |
| Native currency | USDC (18 decimals) |
| Block explorer | https://testnet.arcscan.app |

**USDC contract address:** `0x3600000000000000000000000000000000000000`
This is Arc's native USDC system contract, not a typical deployed ERC-20. Reads and transfers still work through the standard ERC-20 interface (`balanceOf`, `decimals`, `transfer`). Note that this ERC-20 interface uses 6 decimals even though the native gas token uses 18, the app handles both correctly.

**Receiving wallet:** `0xfe75A5eD6bf1b10Ea5a5b4f37F52Fb7373bE8699`
This is the address that collects every customer payment. Only its public address lives in the code, no private key is ever needed here.

If any of these change (a new Firebase project, a new receiving wallet, updated Arc network details), update the corresponding constant at the top of the script.

## Firestore structure

**`invoices` collection**
| Field | Type | Notes |
|---|---|---|
| `amount` | number | Amount in USDC |
| `description` | string | Shown to the customer |
| `status` | string | `"unpaid"` or `"paid"` |
| `createdAt` | timestamp | Used to sort the invoice list |

**`payments` collection**
| Field | Type | Notes |
|---|---|---|
| `invoiceId` | string | ID of the invoice that was paid |
| `txHash` | string | On-chain transaction hash |
| `amount` | number | Amount paid in USDC |
| `walletAddress` | string | Wallet that sent the payment |
| `confirmedAt` | timestamp | Server timestamp set on write |

## Security rules

Applied in Firebase under Firestore Database → Rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /invoices/{invoiceId} {
      allow read: if true;
      allow update: if request.auth != null
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status'])
        && request.resource.data.status == 'paid';
      allow create, delete: if false;
    }
    match /payments/{paymentId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.keys().hasAll(['invoiceId', 'txHash', 'amount', 'walletAddress', 'confirmedAt']);
      allow update, delete: if false;
    }
  }
}
```

Anyone can read invoices. Only an authenticated visitor can write a payment record or flip an invoice to paid, and even then only the `status` field can change on an invoice. The app signs every visitor in anonymously on load so these writes work without a login screen. Anonymous sign-in must be enabled under Authentication → Sign-in method for this to work.

## Adding test data

Firestore Database → Data → Start collection → `invoices` → Auto-ID, then add fields:
- `amount` (number)
- `description` (string)
- `status` (string) → `"unpaid"`
- `createdAt` (timestamp) → now

## Getting testnet funds

Visit faucet.circle.com, select Arc Testnet, paste in a test wallet address, and request USDC. Use a different wallet for testing payments than the one set as the receiving address, so you can see funds actually move between the two.

## Deploying to Vercel

1. Push `index.html` to a GitHub repo (or use the Vercel CLI to deploy the folder directly without Git).
2. Import the repo into Vercel, or run `vercel` from the project folder.
3. No build command or output directory is needed, it's a static file.
4. Vercel gives you a live URL once deployed.

## Extending this

The script is organized into commented sections, in this order:

1. Configuration constants
2. Imports (ethers, Firebase)
3. App state and small helpers
4. Firebase anonymous auth
5. Wallet connection
6. Network switching (add/switch to Arc Testnet)
7. USDC balance reading
8. Firestore reads for invoices, and the invoice picker
9. Pay screen rendering and state transitions (review, pending, success, error)
10. Transaction sending
11. Firestore writes (payment record + invoice status update)
12. Firestore reads for payment history

Each section is a reasonable place to extend the app, for example adding a login screen instead of anonymous auth, supporting multiple receiving wallets, or adding invoice creation from within the app.


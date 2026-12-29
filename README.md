# OrbitPay Agent

OrbitPay Agent is a policy-guarded AI agent payments project built on Stellar.

It lets an AI agent make Stellar payments only within explicit guardrails:

- **Spending caps** — payments are bounded by configured limits.
- **Allowlist** — payments can only go to approved destinations.
- **Memo escrow** — escrow flows carry memos for traceability.
- **Claimable balances** — funds can be sent as claimable balances and claimed by the recipient.
- **Horizon receipts** — payment, escrow, and claim activity is verifiable through Horizon transaction receipts.

## Run instructions

```bash
npm install && npm test && npm run demo
```

## Stellar transaction receipts

- Payment: `245be5f4782a13d5329abdd9e31c3d38300eb870a6c0ddc460ac366344b7eb47`
- Escrow: `8b62e66e2fd6e781b7ab568fc33e3706ad6d559c6a2cbcfe492558078544dd01`
- Claim: `e4eccfd253e93429339fabd5e7c3e39d08b31adf5df17bc6f877da68c182e707`

## Hackathon

Built for Stellar Hacks: Full Orbit on DoraHacks.

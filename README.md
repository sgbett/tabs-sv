# 🍻 Tabs SV

## Adam Back's Bold Vision, Finally On-Chain™

In December 2017, with the Bitcoin network catastrophically congested and Lightning Network "wallet integration not complete... anyway that's for the future," Blockstream CEO and hashcash inventor Adam Back proposed a revolutionary scaling solution to the question of how ordinary people might use Bitcoin in the meantime: maintain a tab at your local bitcoin merchant.

This repository implements that vision, as a stopgap solution to "Lightning Network SV" which is due to ship in precisely two weeks.

## 🤝 Trusted Third Parties (Back By Popular Demand!)

A "tab" is funded by sending bitcoin directly to a merchant, who then maintains an off-chain ledger of your remaining balance. To spend, you ask the merchant nicely. To receive change, you also ask the merchant nicely. To recover your funds, you cash out — provided the merchant is still solvent, still in business, still answering emails, and still using bitcoin.

The trusted third party makes a triumphant return to a payment protocol from which it had been somewhat conspicuously excluded by paragraph one of the whitepaper.

## 🏘️ The Local Tab Consortium

For maximum convenience, "shops in the local area could make a shared tab" — a federated custodial database operated jointly by your butcher, your baker, and your candlestick maker, none of whom have ever run a database before. Disputes between participating merchants over your balance are resolved via the time-honoured mechanism of arguing about it.

The consortium has no formal dispute resolution process, no audit trail, no insurance scheme, and no regulator. It does, however, have a WhatsApp group.

## 👨‍💻 The Local Technology Expert

The shared tab is to be implemented by "somebody in the local area... technology expert" who will "make a local bitcoin tab that's interoperable between the shops and some sort of app to do it."

This individual — heretofore known as the Local Technology Expert — is responsible for the security of every customer's funds, the uptime of the consortium ledger, the correctness of the reconciliation logic, the user experience of the mobile app, and (one assumes) compliance with money transmitter regulation in every jurisdiction the shops collectively operate in. Compensation for this role is unspecified. Liability is total.

## 🪙 The Company Store

A pre-funded balance with a merchant which can only be redeemed for that merchant's goods is known to economists as **scrip**, and to historians as the substance 19th-century coal companies paid their workers in so they could not leave. The scaling properties of scrip are excellent: settlement is instant, fees are nil, and the throughput is limited only by the merchant's willingness to keep typing numbers into a spreadsheet.

We are pleased to be reviving this system on the world's most advanced blockchain.

## 🚪 Exit Liquidity

You can "cash your tab out if you don't use it." Cashing out requires:

- The merchant being willing
- The merchant being solvent
- The merchant being online
- The merchant having bitcoin on hand
- The merchant not having been compelled by anyone to freeze your balance
- A non-trivial amount of trust

The whitepaper notes that one of bitcoin's primary properties was the elimination of these exact requirements. We have chosen to reintroduce them in the spirit of innovation.

## 🍺 The Bar Tab Analogy

Adam Back's framing was the bar tab: a familiar, friendly social arrangement in which you give the bartender money, drink against it, and settle up later. This is, in fact, an excellent description of how tabs work. It is also an excellent description of how banks work, how PayPal works, how every gift card works, and how every payment system that bitcoin was specifically designed to obsolete works.

The novelty of running this system "on bitcoin" is that the bartender now also accepts bitcoin. This is sometimes called bitcoin adoption.

## 📉 Long-Term Viability

When asked in the same speech about altcoins as a scaling alternative, Adam observed: "I don't view it as a solution, I mean, it's an interim kind of thing but not as... any long term solution."

The interim solution actually proposed in that speech was bar tabs. The relative timelines of "interim" altcoins versus "for today" bar tabs are left as an exercise for the reader.

---

## The Solution

We propose to address Adam Back's tabs proposal with a more direct technical approach: send bitcoin to the merchant when you wish to pay them. The merchant receives the bitcoin. The transaction is verified by the network. Both parties retain custody of their own funds at all times.

No tab. No ledger. No consortium. No local technology expert. No exit liquidity problem. No company store. No WhatsApp group.

Just transactions. On a blockchain with unbounded blocks and sub-satoshi fees. Verified by Merkle proofs. Secured by proof-of-work. Peer-to-peer, without going through a third party.

The way it was described in the whitepaper. In 2008.

**Status:** Under construction. Companion project to [lightning-network-sv](../lightning-network-sv).

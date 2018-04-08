**Getting Started: Create Wallet **
If you're a seasoned bitcoiner, you can probably skim this section or skip straight ahead to the Examples section. But if you're relatively new or just want a refresher, this section will help you understand how wallets actually work.

**Wallets**
In the most basic sense, a bitcoin wallet is data that enables you to receive and spend bitcoins. Wallets come in many different types and designs, and assessing all the options can be overwhelming. Fortunately, bcoin implements the latest specifications for structuring wallets that are easy to backup, easy to restore, and that work just as well for a bitcoin novice making their first transactions as for a business with millions of users depositing and withdrawing bitcoin.

const bcoin = require('bcoin').set('testnet');
const WalletDB = bcoin.WalletDB;
const WalletKey = bcoin.wallet.WalletKey;
const KeyRing = bcoin.keyring;
const Mnemonic = bcoin.hd.Mnemonic;
const HD = bcoin.hd;

walletExample().catch(console.error.bind(console));

async function walletExample() {
    //for demonstration purposes, we'll be creating a temporary wallet in memory
    const wdb = new WalletDB({ db: 'memory' });
    await wdb.open();
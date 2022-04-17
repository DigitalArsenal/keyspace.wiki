# KEYSPACE

## Abstract

KEYSPACE is a decentralized framework for publishing space data using Bitcoin / Ethereum ([Secp256k1](https://www.secg.org))  keys for digital signing / encryption.  Use of these keys allows for easily verifiable digital signature creation, encryption using [ECIES](https://en.wikipedia.org/wiki/Integrated_Encryption_Scheme), the ability to use freely available infrastructure like public blockchains, [third-party wallets](https://walletconnect.com), and [IPFS](https://ipfs.io/) and [IPNS](https://docs.ipfs.io/concepts/ipns/#example-ipns-setup-with-cli) for publishing data.

## Background

The United States Government (USG) began publishing space data, a list of cataloged space objects and associated metadata, through [_NASA Prediction Bulletins_](https://en.wikipedia.org/wiki/Two-line_element_set), and later through the official space data portal at [Space-Track.org](https://space-track.org).  This data set is usually referred to as the "Public Space Catalog", and is shared under [USG Title 10 Sec. 2274](https://www.law.cornell.edu/uscode/text/10/2274). 

Currently, publishing any other space data usually means self-hosting it (making discovery difficult), or sending it to a trusted centralized source, like Space-Track, the [Unified Data Library](https://unifieddatalibrary.com/), or [NASA](https://data.nasa.gov/).  The data hosted at these sites is usually not digitally signed, and if it is, there is no open-source / publicly auditable public key infrastructure ([PKI](https://en.wikipedia.org/wiki/Public_key_infrastructure)) available to provide validation / verification.

## Concept

Users will generate / import keys in the KEYSPACE app.  Users can then create trust relationships using [GPG/PGP](https://gpgtools.tenderapp.com/kb/faq/what-is-ownertrust-trust-levels-explained) trust levels.  This is done by writing the trust level data in a transaction between two keys/addresses using [OP_RETURN](https://en.bitcoin.it/wiki/OP_RETURN) field for Bitcoin or the [extraData](https://ethereum.github.io/yellowpaper/paper.pdf) field for Ethereum.  The KEYSPACE app (or any app that can access the blockchain) will be able to read the "[web of trust](https://en.wikipedia.org/wiki/Web_of_trust)" from the blockchain.

Data will be signed using the keys, and both data and signature published to IPFS.  Data discovery methods include publishing key and IPFS content hash to a centralized location, publishing the IPFS hash to a blockchain transaction (can even send it to the [same address](https://live.blockcypher.com/btc/address/1o1oiXfMHPXMY6kxeZfXSHsYKWp9DqtU7/)), or using the [IPNS hash derived from the key](https://github.com/DigitalArsenal/keyconvert/blob/main/src/keyconvert.ts#L195) to point an Ethereum Name Service ([ENS](https://ens.domains/)) domain to published IPFS data, [like this example](https://ipfs.io/ipns/celestrak.eth/).

Data will be compliant with the standards at [SpaceDataStandards.org](https://spacedatastandards.org/).


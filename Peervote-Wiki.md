# Voting process

![Process diagram (SVG)](http://peervotes.appspot.com/static/process.svg?4)

# Main modules

## Organizer module

### Ballot CRUD

* create ballot
* update ballot
* delete ballot

### Voter CRUD

* create voter
* update voter
* delete voter

### Candidate CRUD

* create candidate
* update candidate
* delete candidate

### Other features

#### initialize ballot
* create O address
* organizer public address O should be multisig secured
* wait for funds to arrive in O

#### get ballot state
* created
* address O funded
* voters list validated
* candidates list validated
* F addresses funded
* ...

#### Register/validate voter
* register and validate voter identity
* register and validate voter public address A

#### Register/validate candidate
* register and validate candidate identity
* create/register and validate candidate public address C used for signing transactions
* create candidate public P2SH 2-of-2-multisig(0, C) address R used for collecting votes
* candidate public address R should be multisig secured

#### generate B address on anonymous voter request
* create address B P2SH 2-of-2 multisig (O, D) where D is voter anonymous pubKey
* should be protected against abuse to avoid DoS

#### relay voter address B blind signing requests to candidates
* voter needs to be strongly authenticated by signing blinded B address with its public address A privKey

#### validate B address sent by anonymous voter
* validate B address and signatures from candidates sent by voter
* create address F P2SH N-of-N multisig (O, C1, C2, ...)
* send funds from O to F
* wait for F to receive funds
* create transaction to send coins from F to B
* have this transaction signed by all candidates
* broadcast transaction

#### validate voting transaction sent by voter
* verify transaction input is valid (valid B address, funds originating from O, etc.) 
* verify transaction output (valid V address, etc.)
* broadcast transaction or return it signed to user

#### reveal vote
* create and sign transaction to send funds from V to R
* send transaction to candidate C for signing and broadcast
* broadcast transaction if not handled by candidate C

##### Vote

## Candidate module

### Features

#### initialize
* create RSA key for signing blinded voter B addresses

#### sign B blinded voter address
* voter needs to be strongly authenticated by having signed blinded B address with its public address A privKey
* remember to use a different blinding factor for each voter
* candidate must only sign one B blinded address and only once for each voter

#### reveal vote
* sign transaction to send funds from V to R
* broadcast transaction if not handled by organizer

## Voter module

### Features

#### Create key pair (a, A), A will be publicly linked to voter identity

#### Create anonymous key pair (d, D)

#### Anonymously request B address from organizer
* send D as a parameter of request, B is a P2SH 2-of-2 multisig (O, D)

#### Gather B address signatures from candidates
* request blinding factors from each candidate
* blind B address
* sign blinded B address with 'a'
* send blinded B address, blinded B address 'a' signature to each candidate for signing
* wait for each candidate returning blinded signatures
* unblind returned signatures

#### Send B address and corresponding signatures by candidates to organizer
*

#### Vote by spending funds from B to V
* create transaction spending funds from B to V a P2SH address 2-of-3 multisig (O, D, C)
* send transaction for signing (and broadcast?) to organizer
* broadcast signed transaction if not already done by organizer
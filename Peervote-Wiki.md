# Main modules

## Organizer module

### Ballot

#### CRUD

* create ballot
* update ballot
* delete ballot

#### Other features

#### initialize ballot
* create O address
* wait for funds to arrive in O

#### get ballot state
* created
* address O funded
* voters list validated
* candidates list validated
* F addresses funded
* ...

#### generate B address for anonymous voter
* create address B P2SH 2-of-2 multisig (O, D) where D is voter anonymous pubKey

#### relay voter blind signing requests to candidates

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
* verify transaction output (valid B' address, etc.)
* broadcast transaction or return it signed to user

#### reveal vote
* create and sign transaction to send funds to C
* send transaction to C for signing and broadcast
* broadcast transaction if not done by C

### Voter

#### CRUD

* create voter
* update voter
* delete voter

### Other features

#### Sign funding transaction to F address

#### Create anonymous key pair (d, D)

#### Anonymously request B address from organizer
* send D as a parameter of request, B is a P2SH 2-of-2 multisig (O, D)

#### Gather B address signatures from candidates
* request blinding factors from each candidate
* blind B address
* sign B address with A pubkey
* send blinded B address, B address A signature to each candidate from signing
* wait for each candidate returning blinded signatures
* unblind returned signatures

#### Send B address and corresponding signatures by candidates to organizer
* if B 

#### Vote


### Candidate

#### CRUD

* create candidate
* update candidate
* delete candidate

## Candidate module

## Voter module




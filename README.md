# Voting DApp

A decentralized voting application on Ethereum. An election organizer registers candidates and authorizes voters, and each authorized voter can cast exactly one vote. Every vote is recorded transparently on-chain.

> **Status: 🚧 Work in progress.** The smart contract is written and deploys successfully. The Next.js frontend is only scaffolded so far.

## Smart Contract

[`contracts/VotingContract.sol`](contracts/VotingContract.sol) (contract `Create`) uses OpenZeppelin `Counters` for IDs.

| Function | Access | Description |
|----------|--------|-------------|
| `setCandidate(address, age, name, image, ipfs)` | Organizer only | Register a candidate |
| `voterRight(address, name, image, ipfs)` | Organizer only | Authorize a voter |
| `vote(candidateAddress, candidateVoteId)` | Authorized voters | Cast a single vote |
| `getCandidate()` / `getCandidateLength()` | Public | List candidates |
| `getCandidatedata(address)` | Public | Candidate details and vote count |
| `getVoterList()` / `getVoterLength()` | Public | List authorized voters |
| `getVoterdata(address)` | Public | Voter details |
| `getVotedVoterList()` | Public | Addresses that have already voted |

Rules enforced on-chain:
- Only the deployer (`votingOrganizer`) can add candidates and voters.
- A voter can't be registered twice.
- Each voter can vote only once.

Events: `CandidateCreate`, `VoterCreated`.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Smart contract | Solidity ^0.8.9, OpenZeppelin Contracts |
| Development | Hardhat |
| Frontend | Next.js 14, React 18, TypeScript, CSS Modules |

## Getting Started

```bash
git clone https://github.com/joelak07/VotingDAPP.git
cd VotingDAPP
npm install

# Compile the contract
npx hardhat compile

# Start a local chain and deploy
npx hardhat node
npx hardhat run scripts/deploy.js --network localhost

# Run the frontend
npm run dev
```

## Roadmap

- [x] Voting smart contract
- [x] Deployment script
- [ ] Wallet connection and contract context (`context/Voter.js`)
- [ ] Candidate registration page
- [ ] Voter authorization page
- [ ] Voter list and voting UI
- [ ] IPFS uploads for candidate and voter images

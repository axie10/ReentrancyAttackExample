# Reentrancy Attack — Proof of Concept
 
A minimal, educational demonstration of the most iconic smart contract vulnerability in Ethereum's history. This repository contains two Solidity contracts that illustrate how a reentrancy attack works and how to prevent it.

## Overview
 
A reentrancy attack exploits the order of operations inside a vulnerable function. When a contract sends ETH to an external address **before** updating its internal state, the recipient can call back into the original function and repeat the withdrawal — draining funds that no longer belong to them.
 
This is the same class of vulnerability that led to the DAO hack in 2016 (60M USD lost) and ultimately caused the Ethereum / Ethereum Classic chain split.

## Contracts
 
### SimpleBank.sol
 
A basic vault contract where users can deposit and withdraw ETH.
 
The active `withdraw` function is intentionally vulnerable: it sends ETH to the caller via `.call{value: ...}` **before** setting the user's balance to zero. This violates the Checks-Effects-Interactions (CEI) pattern and opens the door to reentrancy.
 
A commented-out version of `withdraw` shows the secure implementation using the CEI pattern, where the balance is updated before the external call.

### Attacker.sol
 
A malicious contract designed to exploit the vulnerable `withdraw` function.
 
The attack flow works as follows:
 
1. The attacker calls `attack()` with some ETH (e.g. 1 ETH), which deposits into SimpleBank.
2. `attack()` immediately calls `withdraw()` on SimpleBank.
3. SimpleBank sends the attacker's balance via `.call{value: ...}`.
4. The `receive()` function in the Attacker contract is triggered upon receiving ETH.
5. Inside `receive()`, the attacker calls `withdraw()` again — before SimpleBank has updated the balance to zero.
6. This loop repeats until SimpleBank is completely drained.

## The Vulnerability
 
```
Vulnerable order (current code):
 
1. CHECK    →  Verify user has balance >= 1 ether           ✓
2. CHECK    →  Verify contract has funds                    ✓
3. INTERACT →  Send ETH to msg.sender via .call()           ← external call
4. EFFECT   →  Set userBalance[msg.sender] = 0              ← too late
```
 
Between steps 3 and 4, the caller regains control of execution. If the caller is a contract with a `receive()` function, it can re-enter `withdraw()` while `userBalance[msg.sender]` still holds the original value.

## The Fix — CEI Pattern
 
The Checks-Effects-Interactions pattern reorders the operations so that all state changes happen before any external call:
 
```
Secure order (CEI):
 
1. CHECK    →  Verify user has balance >= 1 ether           ✓
2. CHECK    →  Verify contract has funds                    ✓
3. EFFECT   →  Set userBalance[msg.sender] = 0              ← state updated first
4. INTERACT →  Send ETH to msg.sender via .call()           ← safe now
```
 
Now, if the attacker re-enters `withdraw()`, the balance is already zero and the first check fails.
 
For additional protection, production contracts typically combine CEI with OpenZeppelin's `ReentrancyGuard` modifier (`nonReentrant`), which acts as a mutex lock preventing any re-entrant calls.

## How to Run
 
This project uses [Foundry](https://book.getfoundry.sh/).
 
```bash
# Install dependencies
forge install
 
# Compile
forge build
 
# Run tests
forge test -vvvv
```

## Potential Improvements
 
These are minor refinements that would bring the code closer to production quality:
 
- The secure (commented-out) version of `withdraw` references an undefined `amount` variable — it should use `userBalance[msg.sender]`.
- Solidity naming convention for functions is camelCase without mid-word capitals: `withdraw` instead of `withDraw`.
- In `totalBalance()`, the local variable `totalBalance_` shadows the function name. This compiles but is a code smell.
- The check `address(this).balance <= 0` can be simplified to `== 0` since `uint256` can never be negative.

## Key Takeaways
 
- **Never** send ETH or make external calls before updating your contract's state.
- The CEI pattern (Checks-Effects-Interactions) is the most important security pattern in Solidity.
- Any external call (`.call()`, `.transfer()`, `.send()`, or calls to other contracts) can transfer control to untrusted code.
- Use OpenZeppelin's `ReentrancyGuard` as a second layer of defense alongside CEI.
- Reentrancy is not limited to ETH transfers — any callback mechanism (ERC-777 hooks, ERC-721 `onERC721Received`) can be a vector.

## Resources
 
- [Solidity Documentation — Security Considerations](https://docs.soliditylang.org/en/latest/security-considerations.html)
- [OpenZeppelin ReentrancyGuard](https://docs.openzeppelin.com/contracts/5.x/api/utils#ReentrancyGuard)
- [The DAO Hack — Explained](https://www.gemini.com/cryptopedia/the-dao-hack-makerdao)
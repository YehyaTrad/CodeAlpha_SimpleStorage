# Simple Storage Smart Contract  
**CodeAlpha Blockchain Development Internship – Task 1**

## 📌 Project Overview
This project is a basic Ethereum smart contract written in **Solidity** as part of the **CodeAlpha Blockchain Development Internship**.

The smart contract demonstrates how to:
- Store a value on the blockchain
- Modify the value using functions
- Read the value publicly from outside the contract

---

## 🛠️ Technologies Used
- **Solidity (v0.8.x)**
- **Remix IDE**
- **Ethereum Virtual Machine (Remix VM)**

---

## 📄 Smart Contract Features
- Declares an integer variable stored on the blockchain
- `increment()` function increases the value by 1
- `decrement()` function decreases the value by 1
- Public variable allows external read access
- Successfully compiled, deployed, and tested in Remix IDE

---

## 📜 Smart Contract Code

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    int public value;

    function increment() public {
        value = value + 1;
    }

    function decrement() public {
        value = value - 1;
    }
}

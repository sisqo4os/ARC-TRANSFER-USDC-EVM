# 🚀 ARC Transfer USDC EVM

A TypeScript application for securely transferring **USDC** across multiple EVM-compatible testnets using **Circle's USDC contracts** and the **Viem** library.

## 📖 Overview

This project demonstrates how to build a blockchain application that:

- Transfers USDC between wallets
- Supports multiple EVM testnets
- Uses Viem for blockchain interactions
- Secures private keys using environment variables
- Waits for transaction confirmation
- Displays transaction hashes and explorer links

---

## ✨ Features

- Multi-chain USDC transfers
- Secure wallet management using `.env`
- Interactive network selection
- Reads wallet USDC balance
- ERC-20 token transfers
- Transaction confirmation
- Error handling

---

## 🛠 Technologies Used

- TypeScript
- Node.js
- Viem
- Dotenv
- Circle USDC Contracts

---

## 📂 Project Structure

```text
transfer-usdc-evm/
│
├── .env
├── .gitignore
├── README.md
├── index.ts
├── package.json
├── package-lock.json
└── tsconfig.json
```

---

## ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/sisqo4os/ARC-TRANSFER-USDC-EVM.git
```

Navigate into the project:

```bash
cd ARC-TRANSFER-USDC-EVM
```

Install dependencies:

```bash
npm install
```

---

## 🔐 Configure Environment Variables

Create a `.env` file:

```env
PRIVATE_KEY=0xYOUR_PRIVATE_KEY
RECIPIENT_ADDRESS=0xYOUR_RECIPIENT_ADDRESS
```

> Never commit your `.env` file to GitHub.

---

## ▶ Running the Application

Start the application:

```bash
npm start
```

The application will:

- Prompt you to select a supported EVM testnet
- Check your USDC balance
- Transfer USDC
- Display the transaction hash
- Wait for confirmation
- Print the blockchain explorer link

---

## 📸 Example Output

```text
Select a chain:

1. Arc Testnet
2. Ethereum Sepolia
3. Polygon Amoy

Chain: Arc Testnet

Balance: 50 USDC

Transaction submitted.

Transfer confirmed!
```

---

## 📚 Learning Objectives

This project demonstrates:

- Blockchain development
- ERC-20 token transfers
- Wallet management
- Environment variable security
- Multi-chain architecture
- Viem client usage

---

## 🤝 Contributing

Contributions are welcome!

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Olalekan Olayiwola**

Blockchain Developer

GitHub: https://github.com/sisqo4os
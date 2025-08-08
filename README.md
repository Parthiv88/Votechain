# VoteChain - Blockchain-Based Voting System

A decentralized voting system built with blockchain technology, featuring secure and transparent elections.

## 🚀 Features

- **Blockchain-based voting** for enhanced security and transparency
- **Smart contract integration** using Solidity and Hardhat
- **Web3 integration** for wallet connectivity
- **Admin dashboard** for election management
- **Real-time results** with blockchain verification
- **Multi-election support** for different positions
- **Candidate registration** and verification system
- **Voter registration** with email verification

## 📁 Project Structure

```
VoteChain/
├── backend/           # Node.js backend server
├── contracts/         # Solidity smart contracts
├── final/            # Next.js frontend application
└── hardhat.config.ts # Hardhat configuration
```

## 🛠️ Technology Stack

- **Frontend**: Next.js, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express.js
- **Blockchain**: Solidity, Hardhat, Web3.js
- **Database**: JSON file storage (can be extended to use a database)

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-github-repo-url>
   cd VoteChain
   ```

2. **Install dependencies for all components**
   ```bash
   # Install root dependencies
   npm install
   
   # Install backend dependencies
   cd backend
   npm install
   
   # Install contracts dependencies
   cd ../contracts
   npm install
   
   # Install frontend dependencies
   cd ../final
   npm install
   ```

3. **Environment Setup**
   - Copy `backend/env.example` to `backend/.env` and configure your environment variables
   - Copy `contracts/env.example` to `contracts/.env` and configure your blockchain settings

4. **Deploy Smart Contracts**
   ```bash
   cd contracts
   npx hardhat compile
   npx hardhat deploy
   ```

5. **Start the Backend Server**
   ```bash
   cd backend
   npm start
   ```

6. **Start the Frontend Application**
   ```bash
   cd final
   npm run dev
   ```

## 📖 Usage

1. **Admin Setup**: Access the admin dashboard to set up elections
2. **Candidate Registration**: Candidates can register through the web interface
3. **Voter Registration**: Voters register with email verification
4. **Voting Process**: Voters cast their votes using Web3 wallets
5. **Results**: Real-time results with blockchain verification

## 🔧 Configuration

### Backend Configuration
- Set up environment variables in `backend/.env`
- Configure email settings for voter verification
- Set up blockchain network settings

### Smart Contract Configuration
- Configure network settings in `contracts/hardhat.config.ts`
- Set up deployment scripts in `contracts/scripts/`

## 🧪 Testing

```bash
# Test smart contracts
cd contracts
npx hardhat test

# Test backend API
cd backend
npm test
```

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For support and questions, please open an issue in the GitHub repository. 
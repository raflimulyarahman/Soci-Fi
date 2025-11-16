# SociFi - Social Media Platform with SUI Blockchain Rewards

SociFi is a decentralized social media application that integrates with the SUI blockchain to reward users for their engagement. Users can post content, like posts, and comment on others' posts, earning SUI cryptocurrency rewards for their activities.

## 🚀 Features

- **Social Media Platform**: Create posts with images and captions
- **User Authentication**: Secure wallet-based authentication using SUI blockchain
- **Engagement Rewards**: Earn SUI tokens for:
  - Creating posts
  - Liking other users' posts
  - Commenting on posts
- **Real-time Comments**: View and interact with comments on posts
- **Profile Management**: Set username and profile picture
- **Wallet Integration**: Connect SUI-compatible wallets for authentication

## 🛠️ Tech Stack

### Backend
- **Node.js** with **Express** framework
- **TypeScript** for type safety
- **Prisma** as ORM for database management
- **MySQL** database
- **SUI Blockchain SDK** for cryptocurrency transactions
- **JWT** for authentication

### Frontend
- **React** (v19.1.1) with TypeScript
- **@mysten/dapp-kit** for SUI wallet integration
- **Vite** as build tool
- **Tailwind CSS** for styling
- **React Query** for data fetching and state management
- **Axios** for HTTP requests

## 🔧 Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn package manager
- MySQL database server
- SUI wallet extension (for user interaction)

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd socifi_backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the `socifi_backend` directory with the following variables:
   ```env
   DATABASE_URL="mysql://username:password@localhost:3306/socifi"  # Replace with your MySQL connection string
   JWT_SECRET="your-super-secret-jwt-key"  # Replace with a strong secret
   PORT=4000
   REWARD_AMOUNT_MIST=5000000  # Amount in MIST (0.005 SUI if 1 SUI = 1,000,000,000 MIST)
   REWARD_SENDER_ADDR="sui-wallet-address"  # Your SUI wallet address for sending rewards
   REWARD_SENDER_SECRET="base64-encoded-private-key"  # Your SUI wallet private key (base64 encoded)
   HOST="http://localhost:4000"
   SUI_NETWORK="testnet"  # or "mainnet" for production
   ```

4. **Set up the database:**
   ```bash
   npm run prisma:migrate
   npm run prisma:seed  # If you have seed data
   ```

5. **Start the backend server:**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd socifi_frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables (optional):**
   Create a `.env` file in the `socifi_frontend` directory with the following variables if needed:
   ```env
   VITE_API_URL=http://localhost:4000  # Backend API URL
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

## 🏃‍♂️ Running the Application

### Backend:
1. Ensure your MySQL database is running
2. Navigate to `socifi_backend` directory
3. Run `npm run dev` to start the backend server
4. The backend will be available at `http://localhost:4000`

### Frontend:
1. Navigate to `socifi_frontend` directory
2. Run `npm run dev` to start the frontend development server
3. The frontend will be available at `http://localhost:5173`

## 📋 API Endpoints

### Authentication
- `GET /auth/nonce/:wallet` - Get nonce for wallet authentication
- `POST /auth/verify` - Verify wallet signature and log in/register user

### Posts
- `GET /posts` - Get all posts with user info and engagement counts
- `GET /posts/:id` - Get specific post with comments
- `POST /posts` - Create a new post (requires authentication)

### Engagement
- `POST /likes` - Like a post (requires authentication)
- `POST /comments` - Comment on a post (requires authentication)

### User
- `GET /me` - Get current user info and balance (requires authentication)
- `POST /upload` - Upload profile images

### Admin
- `POST /admin/send-reward` - Send arbitrary reward (dev only)

## 💰 Reward System

SociFi rewards users with SUI cryptocurrency for engagement:
- Creating a post: 0.005 SUI
- Liking another user's post: 0.005 SUI
- Commenting on another user's post: 0.005 SUI

Rewards are sent directly to the user's SUI wallet address upon completing these actions.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License].

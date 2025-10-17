# Voting Simulation

A modern, interactive voting simulation that demonstrates different voting methods and their outcomes. Built with React, Node.js, and SQLite.

## Features

- **Multiple Voting Methods**: Compare First Past the Post, Instant Runoff, Borda Count, Condorcet, and Approval Voting
- **Interactive Voting Interface**: Rank candidates with an intuitive drag-and-drop style interface
- **Real-time Results**: See how different voting methods can produce different winners
- **Beautiful UI**: Formal yet playful design with smooth animations
- **Responsive Design**: Works perfectly on desktop and mobile devices

## Voting Methods Implemented

1. **First Past the Post (FPTP)**: Traditional winner-takes-all system
2. **Instant Runoff Voting (IRV)**: Eliminates candidates with fewest votes until majority is reached
3. **Borda Count**: Points-based system where rankings determine scores
4. **Condorcet Method**: Finds candidate who beats all others in head-to-head comparisons
5. **Approval Voting**: Voters can approve multiple candidates

## Tech Stack

- **Frontend**: React 18, Framer Motion, Lucide React
- **Backend**: Node.js, Express
- **Database**: SQLite
- **Styling**: CSS3 with modern features

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm run install-all
   ```

3. Start the development servers:
   ```bash
   npm run dev
   ```

This will start both the backend server (port 5000) and frontend development server (port 3000).

### Manual Setup

If you prefer to set up manually:

1. **Backend Setup**:
   ```bash
   cd server
   npm install
   npm run dev
   ```

2. **Frontend Setup** (in a new terminal):
   ```bash
   cd client
   npm install
   npm start
   ```

## Usage

1. **Vote**: Navigate to the voting page and rank candidates in order of preference
2. **View Results**: Check the results page to see how different voting methods interpret your vote
3. **Compare Methods**: See how different counting methods can produce different winners

## API Endpoints

- `GET /api/candidates` - Get all candidates
- `POST /api/vote` - Submit a vote
- `GET /api/results` - Get voting results for all methods
- `GET /api/stats` - Get voting statistics
- `POST /api/reset` - Reset all votes (for testing)

## Project Structure

```
voter-simulation/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── App.js         # Main app component
│   │   └── index.js       # Entry point
├── server/                # Node.js backend
│   ├── database.js        # Database setup
│   ├── votingMethods.js   # Voting algorithms
│   └── index.js          # Express server
└── package.json          # Root package.json
```

## Contributing

Feel free to submit issues and enhancement requests!

## License

MIT License

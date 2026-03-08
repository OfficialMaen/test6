# LCL-Level Challenge List - Setup Guide

## Features
- Leaderboard for Geometry Dash community levels
- User login/register system
- Level submission and admin approval workflow
- Delete and Replace functionality for admin
- YouTube video thumbnail display
- Large responsive menu on the left

## Installation

### Prerequisites
- Node.js and npm installed

### Frontend Setup
1. Navigate to the project directory
2. Install dependencies: `npm install`
3. Create a `.env` file in the root directory:
   ```
   REACT_APP_API_URL=http://localhost:3002
   ```
4. Start the frontend: `npm start`
   - Opens on http://localhost:3000 or http://localhost:3001

### Backend Setup
1. Open another terminal in the same directory
2. Start the backend: `node server.js`
   - Runs on http://localhost:3002 (or PORT from environment variable)

## Environment Variables

### Frontend (.env)
- `REACT_APP_API_URL` - Backend API URL (default: http://localhost:3002)

### Backend (process.env)
- `PORT` - Backend server port (default: 3002)

## Admin Account
- Email: `maencopra@gmail.com`
- Password: `maenissocool12345gGs`

## Usage

1. Register a new account or log in
2. Go to "Send levels" to submit a new level with:
   - Level Name
   - Level ID
   - YouTube Video URL
   - Creator name
   - Verifier (optional)
3. Admin can approve, delete, or replace pending levels
4. Approved levels appear in the leaderboard

## Deployment

For deployment to production (e.g., Heroku, Vercel):

1. Set the `REACT_APP_API_URL` environment variable to your production backend URL
2. Build the frontend: `npm run build`
3. Deploy the backend separately (ensure it has `PORT` set correctly)
4. Update CORS settings in server.js if needed for your domain

## License
This project is for the LCL community.

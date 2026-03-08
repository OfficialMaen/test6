# LCL-Level Challenge List

A React-based web application for managing and displaying Geometry Dash community level challenges with admin controls.

## Features
✅ **Leaderboard** - Display approved challenge levels  
✅ **User Authentication** - Register and login system  
✅ **Level Submission** - Users can submit new levels for approval  
✅ **Admin Dashboard** - View pending levels, approve/delete/replace  
✅ **YouTube Integration** - Auto-display video thumbnails  
✅ **Responsive Menu** - Large left-side navigation  
✅ **Discord Integration** - Quick link to join Discord  

## Quick Start

See [SETUP.md](SETUP.md) for detailed setup instructions.

**Local Development:**
```bash
# Terminal 1: Start frontend
npm install
npm start

# Terminal 2: Start backend
node server.js
```

Then open http://localhost:3000 in your browser.

## Admin Account (Local Testing)
- Email: `maencopra@gmail.com`
- Password: `maenissocool12345gGs`

## Environment Variables
Copy `.env.example` to `.env` and update:
```
REACT_APP_API_URL=http://localhost:3002
```

## Technologies
- **Frontend:** React, TypeScript, React Router
- **Backend:** Node.js, Express, CORS
- **Storage:** In-memory (can be connected to a database)

## Deployment
For production deployment, see [SETUP.md](SETUP.md) for environment variable configuration.

## Contact
Join us on Discord for more information!

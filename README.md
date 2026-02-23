# EduMate

EduMate is a collaborative learning platform designed to connect students based on their academic strengths and learning needs. It facilitates peer-to-peer collaboration, study groups, and knowledge sharing.

## Features

- **Peer Matching**: Find study partners based on shared academic goals and complementary strengths.
- **Collaborative Profiles**: Showcase your skills and areas where you'd like to help or receive help.
- **Connection Management**: Track and manage your academic connections.
- **Responsive Design**: Accessible across various devices.

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB (Mongoose)
- **Templating Engine**: EJS
- **Authentication**: Express Session, Bcrypt
- **Styling**: Tailwind CSS

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- [MongoDB](https://www.mongodb.com/try/download/community) installed and running locally

### Installation

1. Clone the repository:
   ```sh
   git clone <YOUR_GIT_URL>
   ```

2. Navigate to the project directory:
   ```sh
   cd EduMate
   ```

3. Install dependencies:
   ```sh
   npm install
   ```

4. Set up environment variables:
   Create a `.env` file in the root directory (refer to `.env.example` or create one with the following):
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/EduMateUsers
   SESSION_SECRET=your_session_secret_here
   ```

5. Start the server:
   ```sh
   npm start
   ```

The application will be available at `http://localhost:5000`.

## Directory Structure

- `views/`: EJS templates for the frontend.
- `public/`: Static assets (CSS, JS, Images).
- `config.js`: Database configuration and schemas.
- `index.js`: Main application entry point and routes.

# AI Interview Platform - India Jobs

🤖 **AI-powered job interview platform connecting job seekers with employers in India**

An innovative hiring solution that uses artificial intelligence to conduct initial screening interviews, evaluate candidates, and streamline the recruitment process. The platform features real-time video interviews, smart candidate matching, comprehensive assessment reports, and automated feedback systems.

## ✨ Features

- **AI-Driven Interviews**: Automated initial screening interviews evaluating technical and soft skills
- **Smart Candidate Matching**: Intelligent matching based on skills, experience, and cultural fit
- **Real-Time Video Interviews**: Live video/audio interviews with device management
- **Comprehensive Reports**: Detailed assessment reports with candidate strengths and growth areas
- **Screen Recording**: Capture technical assessments and problem-solving approaches
- **Time-Saving**: Reduce hiring time by 70% with 24/7 automated interviews
- **Feedback System**: Constructive feedback for all candidates, improving overall experience
- **User Authentication**: Secure authentication with Clerk
- **Job Search & Discovery**: Advanced job search with filtering by skills, companies, and roles

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **UI Components**: shadcn-ui, Radix UI, Tailwind CSS
- **Authentication**: Clerk
- **State Management**: React Query, React Hooks
- **Routing**: React Router DOM
- **Real-time**: WebSocket support for live interviews
- **Forms**: React Hook Form, Zod validation

## 🚀 Getting Started

### Prerequisites

- Node.js & npm (install with [nvm](https://github.com/nvm-sh/nvm#installing-and-updating))

### Installation

```sh
# Clone the repository
git clone <YOUR_GIT_URL>

# Navigate to the project directory
cd ai-interview-india-jobs

# Install dependencies
npm install

# Create .env.local file with your environment variables
# VITE_CLERK_PUBLISHABLE_KEY=your_clerk_key_here

# Start the development server
npm run dev
```

## 📝 Environment Variables

Create a `.env.local` file in the root directory:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

## 🏗️ Project Structure

```
src/
├── components/     # Reusable UI components
├── pages/          # Page components
├── context/        # React context providers
├── hooks/          # Custom React hooks
├── lib/            # Utility functions and constants
└── main.tsx        # Application entry point
```

## 📄 Project info

**URL**: https://lovable.dev/projects/22c8fd13-a4b8-4d3a-92e5-7b9b73099412

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/22c8fd13-a4b8-4d3a-92e5-7b9b73099412) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/22c8fd13-a4b8-4d3a-92e5-7b9b73099412) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/tips-tricks/custom-domain#step-by-step-guide)

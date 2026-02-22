Getting Started
1. Clone the repository
git clone <your-repo-url>
cd <repo-name>
2. Install dependencies
npm ci

Running npm ci instead of npm install installs exact dependency versions from the lockfile (package-lock.json). This is recommended if you want consistent and reproducible installs across different machines and environments.

3. Environment Variables

Create a .env.local file in the root directory:

PUSHER_APP_ID=your_app_id
PUSHER_KEY=your_key
PUSHER_SECRET=your_secret
PUSHER_CLUSTER=your_cluster
NEXT_PUBLIC_PUSHER_KEY=your_key
NEXT_PUBLIC_PUSHER_CLUSTER=your_cluster
4. Run the development server
npm run dev

Open http://localhost:3000 in your browser.
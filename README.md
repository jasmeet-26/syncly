**Syncly**,
Syncly is a modern cloud-based file storage application that allows users to securely upload, manage, and access files with built-in authentication and seamless performance.
Built using Next.js and Appwrite, Syncly delivers a clean user experience with real-time storage capabilities and scalable backend services.

🚀 Features
• 🔐 User Authentication (powered by Appwrite)
• ☁️ 2GB Cloud Storage per user
• 📁 Upload, rename, delete, and manage files
• 🔎 Search, filter, and sort files efficiently
• 📱 Fully responsive UI (mobile + desktop)
• ⚡ Fast and optimized performance with Next.js

🛠️ Tech Stack
• Frontend: Next.js (App Router), React
• Backend / BaaS: Appwrite
• Styling: Tailwind CSS
• Language: TypeScript

📦 Getting Started

1. Clone the repository
   git clone https://github.com/jasmeet-26/syncly.git
   cd syncly
2. Install dependencies
   npm install
3. Setup environment variables
   Create a .env.local file and add your Appwrite credentials:
   NEXT_PUBLIC_APPWRITE_ENDPOINT=
   NEXT_PUBLIC_APPWRITE_PROJECT=
   NEXT_PUBLIC_APPWRITE_DATABASE=
   NEXT_PUBLIC_APPWRITE_BUCKET=
4. Run the development server
   npm run dev
5. Open in browser
   http://localhost:3000

📁 Project Structure
syncly/
├── app/ # App Router pages & layouts
├── components/ # Reusable UI components
├── lib/ # Utility functions & services
├── public/ # Static assets
├── styles/ # Global styles

✨ Future Improvements
• 📦 Increase storage tiers (free + premium plans)
• 👥 File sharing with access controls
• 🧠 Smart file recommendations
• 📊 Storage usage analytics dashboard

📚 Acknowledgement
This project was inspired by a tutorial from JavaScript Mastery, and extended with custom improvements and enhancements.

👩‍💻 Author
Jasmeet Wahla

⭐ If you found this project useful, consider giving it a star!

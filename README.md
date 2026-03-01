📝 Notes to Quiz Generator

Convert your study notes into interactive quizzes instantly using AI.

This web application allows students and educators to transform plain text notes into structured quiz questions for better learning, revision, and retention.

🚀 Features

📄 Paste or upload study notes

🤖 AI-powered quiz generation

❓ Automatically created multiple-choice questions

⚡ Fast and lightweight frontend built with Vite

🎨 Clean UI using modern fonts (Inter & Outfit)

📱 Fully responsive design

🛠️ Tech Stack

Frontend: React (via Vite)

Build Tool: Vite

Styling: CSS + Google Fonts

AI Integration: (Add your AI service here, e.g., OpenAI API)

📂 Project Structure
notes-to-quiz-generator/
│
├── public/
│   └── vite.svg
│
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   └── components/
│
├── index.html
├── package.json
└── README.md
⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/yourusername/notes-to-quiz-generator.git
cd notes-to-quiz-generator
2️⃣ Install Dependencies
npm install
3️⃣ Run Development Server
npm run dev

The app will run at:

http://localhost:5173
🏗️ Build for Production
npm run build

To preview production build:

npm run preview
🌐 index.html Overview

The main HTML file:

Sets up metadata and SEO description

Loads Google Fonts (Inter & Outfit)

Mounts React app to #root

Uses Vite for module-based bundling

🧠 How It Works

User inputs study notes.

Notes are processed by an AI model.

The AI extracts key concepts.

The app generates quiz questions based on those concepts.

Users can interact with the generated quiz.

📌 Future Improvements

Add question difficulty selection

Support for different quiz types (True/False, Short Answer)

User authentication

Save and export quizzes (PDF / JSON)

Progress tracking dashboard

🤝 Contributing

Contributions are welcome!

Fork the repository

Create a new branch

Commit changes

Submit a pull request

📄 License

This project is licensed under the MIT License.
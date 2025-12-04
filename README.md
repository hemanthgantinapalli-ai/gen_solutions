🚀 InnovateCo — Modern Business Website
A fully responsive, modern website built using HTML, Tailwind CSS, and Firebase Firestore.
This project includes a working contact form connected to Firebase, smooth UI components, and a clean layout optimized for all screen sizes.

📌 Features
🎨 Frontend
Responsive layout using TailwindCSS

Mobile-friendly navigation menu

Clean modern UI with Inter Font

Smooth scrolling and animated components

Multiple structured sections:

Hero / Home

Services

Features

Pricing

Contact

🔥 Backend (Firebase)
Anonymous Authentication enabled

Firestore database integration

Secure Test Mode rules

Contact form data stored automatically under:

swift
Copy code
artifacts/{appId}/public/data/contactMessages/
🏗️ Tech Stack
Layer	Technology
Frontend	HTML5, Tailwind CSS, JavaScript
Backend	Firebase Auth + Firestore
Fonts	Google Fonts (Inter)

📁 Project Structure
bash
Copy code
/
│── index.html          # Main website
│── README.md           # Documentation
│── assets/             # (Optional) Images / media
🔧 Firebase Setup Instructions
Follow these steps to make the contact form work:

1️⃣ Create a Firebase Project
Visit Firebase Console → Create new project → Add Web App

2️⃣ Enable Authentication
Go to Authentication → Sign-in Methods → Anonymous → Enable

3️⃣ Enable Firestore
Firestore Database → Create Database

Choose Test Mode

Select region (recommended: asia-south1 for India)

4️⃣ Replace Your Firebase Config
In the <script type="module"> section of the code, update:

cpp
Copy code
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "...",
  measurementId: "..."
};
(Use the exact values from Firebase → Project Settings)

5️⃣ Firestore Rules (Test Mode Example)
pgsql
Copy code
allow read, write: if request.time < timestamp.date(2025, 12, 31);
📨 Contact Form Flow
When a user submits the form:

✔ Validates all fields
✔ Authenticates user anonymously
✔ Saves data in Firestore automatically
✔ Shows a success or error message box

Data Saved:
css
Copy code
{
  fullName: "John Doe",
  workEmail: "john@example.com",
  subject: "Your Subject",
  message: "User's message",
  timestamp: serverTimestamp(),
  userId: <generated anonymous UID>
}
▶️ How to Run Locally
Just open the HTML file:

diff
Copy code
index.html
Because Firebase works from local file URLs, no server is required.

If needed, you can run a simple server:

nginx
Copy code
npx serve
📦 Deployment Options
You can deploy easily using:

Firebase Hosting

Vercel

Netlify

GitHub Pages

🙌 Author
Developed by Hemanth (InnovateCo Web Project)
If you need hosting, backend setup, or improvements, feel free to ask!

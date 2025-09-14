# Venky Dictionary AI

A modern, interactive dictionary web app powered by **React**, **Framer Motion**, and **Gemini API**. This app allows users to look up English words, fetch detailed meanings, synonyms, antonyms, examples, and export results in **TXT** or **PDF** formats. It also includes **text-to-speech functionality** for an engaging experience.

---

## 🔹 Features

- **Word Lookup:** Enter an English word and fetch its detailed dictionary information.
- **Gemini API Integration:** Uses Google Gemini API for accurate word meanings and examples.
- **Formatted Output:** Displays Word, Phonetic, Part of Speech, Meaning, Synonyms, Antonyms, and Examples with emojis for visual appeal.
- **History Panel:** View search history with a toggleable sidebar.
- **Text-to-Speech:** Speak out the meaning using built-in browser speech synthesis.
- **Export Options:**
  - **TXT File:** Save the result as a plain text file.
  - **PDF File:** Export a styled PDF with a clean table format.
- **Copy to Clipboard:** Quickly copy the result.
- **Animated UI:** Smooth transitions and hover effects using **Framer Motion**.

---

## 🔹 Screenshots

![App Screenshot](./screenshot.png)  
*Example of the main interface with search input, results, and buttons.*

---

## 🔹 Technologies Used

- **Frontend:** React.js, Framer Motion  
- **API:** Google Gemini API (Generative Language Model)  
- **File Exports:** `jspdf` and `jspdf-autotable`  
- **Speech Synthesis:** Built-in `SpeechSynthesisUtterance` API  
- **Styling:** CSS (custom animations and card layouts)  

---

## 🔹 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/venky-dictionary-ai.git
   cd venky-dictionary-ai
Install dependencies:

bash
Copy code
npm install
Set up Gemini API Key:
Replace the placeholder API key in App.jsx with your own:

javascript
Copy code
const API_KEY = "YOUR_GEMINI_API_KEY";
Run the app:

bash
Copy code
npm start
Open http://localhost:3000 in your browser.

🔹 Usage
Enter an English word in the input box.

Press Enter or click Search.

View the meaning, synonyms, antonyms, examples, and phonetics.

Use the buttons to:

Stop Voice: Stop the text-to-speech.

Copy: Copy the result.

Export TXT: Download as a .txt file.

Export PDF: Download a styled .pdf file.

Toggle the History Panel to view previous searches.

🔹 File Structure
pgsql
Copy code
venky-dictionary-ai/
│
├─ public/
│   └─ index.html
│
├─ src/
│   ├─ App.jsx        # Main React component
│   ├─ App.css        # Custom styling
│   └─ index.js       # Entry point
│
├─ package.json
└─ README.md
🔹 Notes
Ensure your Gemini API key is valid and has access to the gemini-2.0-flash model.

The app is fully responsive and works on desktops and mobile devices.

The PDF export feature uses jsPDF and supports a clean, styled table with headers and footers.

🔹 Contributing
Fork the repository.

Create your feature branch: git checkout -b feature-name

Commit your changes: git commit -m "Add feature"

Push to the branch: git push origin feature-name

Open a Pull Request.

🔹 License
This project is MIT licensed.

🔹 Contact
Created by Venky K

GitHub: https://github.com/venkyaarm
Email: venkyaarm@example.com

"# dictionary" 

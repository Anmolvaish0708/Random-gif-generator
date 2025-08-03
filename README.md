# 🎉 Random GIF Generator

A fun, responsive, and dynamic **GIF Generator** built using **React**, **Tailwind CSS**, and the **GIPHY API**. Generate random or keyword-based GIFs with a single click!

## 🔥 Features

- 🔁 Random GIF Generator on page load
- 🔍 GIFs based on user input (tags)
- 🌀 Loading spinner while fetching
- 💡 Custom React Hook for cleaner logic
- ⚡ Fully responsive with Tailwind CSS

## 🧠 Tech Stack

- ⚛️ React JS (with Hooks)
- 🎨 Tailwind CSS
- 🌐 GIPHY Developer API

## 📂 Folder Structure

src/
├── components/
│ ├── Random.js # Component for random GIFs
│ ├── Tag.js # Component for tag-based GIFs
│ └── Spinner.js # Loading indicator
├── hooks/
│ └── Usegif.js # Custom hook for fetching GIFs
├── App.js
├── App.css
├── index.js
└── index.css


## 🚀 Getting Started

Clone and run locally:

```bash
git clone https://github.com/Anmolvaish0708/random-gif-generator.git
cd random-gif-generator
npm install
npm start

🔧 Configuration
To use GIPHY API:

Get a free API key from GIPHY Developers

Add your API key to the custom hook (Usegif.js) like:

const API_KEY = "YOUR_API_KEY";

🧪 Learnings

1. Creating custom hooks in React

2. Optimizing component logic with hooks

3. Real-world API integration

4. Handling loading states and user input

5. Styling with Tailwind CSS

💡 Future Improvements

Download or share GIFs

Add trending/sticker GIF categories

Dark mode toggle

🤝 Contribution
Pull requests are welcome! For major changes, open an issue first to discuss what you’d like to improve.


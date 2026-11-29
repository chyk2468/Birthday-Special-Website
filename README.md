<p align="center">
  <img src=".github/readme/banner.svg" alt="Birthday Special Website" width="100%"/>
</p>

<h1 align="center">Birthday Special Website</h1>

<p align="center"><b>An animated birthday surprise page built with React and Vite</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Core** | React, Vite, JavaScript, CSS3 |

## ❗ Problem Statement

> A plain message or card feels flat for a special birthday. People want something personal and interactive to share.

## 💡 Solution

A small React site with animated effects that opens like a surprise: greeting, visual effects and a personal message, deployable as a single link.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Open the link
2. Intro animation plays
3. Birthday greeting reveals
4. Effects and message
5. Share with friends

</details>

## 🧩 Code Snippet

From [`App.jsx`](App.jsx):

```jsx
const Header = () => (
    <header className="app-header">
        <h1>My Birthday Effects</h1>
    </header>
);

const ImageUploader = ({ onUpload }) => {
    return (
        <section className="upload-area">
            <div className="upload-card" onClick={() => document.getElementById('photo-upload').click()}>
                <input type="file" id="photo-upload" accept="image/*" hidden onChange={(e) => onUpload(e.target.files[0])} />
                <p>Click to upload or drag & drop</p>
            </div>
        </section>
    );
};

const EffectSelector = ({ selectedEffect, onSelect }) => {
    const effects = ['original', 'cartoon', 'sketch', 'neon'];
    return (
        <section className="effects-selector">
            <h3>Select an Effect</h3>
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Birthday-Special-Website.git
cd Birthday-Special-Website
npm install
npm run dev
```

## 📁 Project Structure

```text
Birthday-Special-Website/
├── assets/  (5 files)
├── docs/  (2 files)
├── App.jsx
├── architecture.html
├── git_commits.ps1
├── index.html
├── main.js
├── package.json
├── README.md
└── style.css
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>

# 🔐 React Password Generator

A sleek, fast, and customizable Password Generator built with **React** and modern hooks (`useState`, `useCallback`, `useEffect`, `useRef`). It allows users to generate cryptographically strong passwords tailored to their specific character requirements and copy them to the clipboard instantly.

---

## ✨ Features

- **Custom Length:** Adjust password length dynamically with a range slider.
- **Character Options:** Toggle uppercase, lowercase, numbers, and special symbols.
- **One-Click Copy:** Copy the generated password directly to the clipboard with visual feedback.
- **Instant Generation:** Real-time generation when changing criteria using React hooks optimization.
- **Responsive UI:** Clean, modern interface designed for mobile and desktop screens.

---

## 🛠️ Tech Stack & React Concepts

- **React.js** (Vite / CRA)
- **Tailwind CSS / CSS Modules** (Styling)
- **React Hooks Used:**
  - `useState`: Manages password state, length, and character flags.
  - `useCallback`: Memoizes the generator and copy functions to avoid unnecessary re-creations.
  - `useEffect`: Automatically triggers password generation whenever length or options change.
  - `useRef`: Selects and highlights input text during copy-to-clipboard actions.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed (v16.x or higher recommended).

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/react-password-generator.git](https://github.com/your-username/react-password-generator.git)
   cd react-password-generator

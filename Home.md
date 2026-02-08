# SnapTools Wiki

Welcome to the SnapTools Wiki! This document provides comprehensive documentation for the **SnapTools** project.

## 🏠 Home (Welcome to SnapTools)

**SnapTools** is a comprehensive, open-source web application designed to be the ultimate swiss-army knife for developers, creators, students, and productivity enthusiasts. It offers **100+ free tools** in a single, blazing-fast interface.

> **Privacy First**: SnapTools is built with a client-side-first architecture. Most operations happen directly in your browser, ensuring your data (files, images, text) never leaves your device unless absolutely necessary for external lookups (like DNS or Whois).

### 🌟 Key Highlights
*   **Ad-Free & Tracker-Free**: A clean experience with zero distractions.
*   **Blazing Fast**: Powered by **Vite** and **React**, ensuring instant load times.
*   **100% Responsive**: Works perfectly on desktops, tablets, and mobile devices.
*   **Dark Mode Support**: Beautifully designed dark/light themes for comfortable usage.
*   **PWA Ready**: Install it as a Progressive Web App and use it offline.

---

## 🚀 Getting Started

Quickly get SnapTools running on your local machine for development or personal use.

### Prerequisites
*   **Node.js**: v18.x or higher
*   **Package Manager**: npm (v9+), yarn, or pnpm
*   **Git**: For version control

### Installation

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/iam-sandipmaity/SnapTools.git
    cd SnapTools
    ```

2.  **Install Dependencies**
    ```bash
    npm install
    # or
    yarn install
    # or
    pnpm install
    ```

3.  **Run Development Server**
    ```bash
    npm run dev
    ```
    Open [http://localhost:5173](http://localhost:5173) in your browser.

4.  **Build for Production**
    ```bash
    npm run build
    npm run preview
    # or
    yarn build
    yarn preview
    ```

---

## 🛠️ Tools Collection

SnapTools features a vast array of utilities organized into intuitive categories.

### 🖼️ Image Tools
Powerful in-browser image manipulation without uploading files to a server.
*   **Compressor**: Reduce image size without quality loss.
*   **Converter**: Convert between PNG, JPG, WEBP, and more.
*   **Cropper & Resizer**: Adjust dimensions and aspect ratios.
*   **Filters & Effects**: Apply grayscale, invert colors, or artistic filters.
*   **Base64**: Convert images to Base64 strings and vice-versa.

### 📄 PDF & Document Tools
*   **Merge & Split**: Combine multiple PDFs or extract pages.
*   **Conversion**: PDF to Image, Image to PDF.
*   **Compression**: Optimize PDF file sizes.
*   **Protection**: Add or remove passwords (client-side).

### 💻 Developer & Code Tools
*   **Formatters**: Prettify JSON, XML, HTML, CSS, JavaScript.
*   **Minifiers**: Minify code to save space.
*   **Encoders/Decoders**: Base64, URL, HTML Entity, JWT Decoder.
*   **Diff Checker**: Compare two text/code snippets.

### 🌐 Network & Internet
*   **Whois Lookup**: Check domain registration details.
*   **DNS & IP Lookup**: Analyze DNS records and IP geolocation.
*   **Port Checker**: Test open ports on a server.
*   **Ping Tool**: Check server reachability.
*   **Email Validator**: Verify email format and domain existence.

### 🔒 Security & Encryption
*   **Password Generator**: Create secure, random passwords.
*   **Hash Generator**: MD5, SHA-1, SHA-256, SHA-512 hashing.
*   **Encryption**: AES text encryption/decryption.

### 🧮 Calculators & Converters
*   **Unit Converters**: Length, Weight, Volume, Temperature, Time, Digital Storage.
*   **Financial**: Loan, Interest, Discount, and ROI calculators.
*   **Currency**: Real-time currency exchange rates.
*   **Date & Time**: Time zone converter, age calculator, stopwatch.

### 📱 Content Creation
*   **QR Code**: Generate and scan QR codes (Text, URL, WiFi, VCard).
*   **Social Media**: YouTube thumbnail downloader, tag generators.
*   **Text Tools**: Word counter, case converter, lorem ipsum generator.

---

## 🏗️ Architecture & Tech Stack

SnapTools is built with a modern, performance-focused stack.

### Core Frameworks
*   **Frontend**: React 18 (TypeScript)
*   **Build Tool**: Vite 5.x
*   **Styling**: Tailwind CSS 3.x with `shadcn/ui` components (Radix UI primitives).
*   **Animations**: Framer Motion for smooth transitions.

### Key Libraries
*   **Image Processing**: `browser-image-compression`, `react-image-file-resizer`.
*   **PDF Handling**: PDF-lib, pdfjs-dist.
*   **State Management**: React Context & Hooks (minimal external state bloat).
*   **Routing**: React Router v6 with lazy loading.

### Directory Structure
```
src/
├── components/
│   ├── tools/       # Individual tool implementations (categorized)
│   ├── ui/          # Reusable design system components (buttons, inputs)
├── pages/           # Main route pages
├── hooks/           # Custom React hooks (useLocalStorage, useTheme)
├── lib/             # Utility functions
└── server/          # Server-side logic (where applicable)
```

---

## 🤝 Contributing

We welcome contributions from the community!

1.  **Fork** the repository.
2.  **Create a branch** for your feature: `git checkout -b feature/NewTool`.
3.  **Commit** your changes: `git commit -m 'Add new Markdown preview tool'`.
4.  **Push** to the branch: `git push origin feature/NewTool`.
5.  **Open a Pull Request**.

Please ensure your code follows our linting rules (`npm run lint`) and includes appropriate types.

---

## 🛡️ Privacy Policy Summary

*   **No Data Collection**: We do not store user inputs, uploaded files, or generated outputs on our servers.
*   **Client-Side Processing**: Heavy tasks like image compression, PDF manipulation, and file conversion happen securely within your browser.
*   **External APIs**: Some tools (like Currency Converter or Whois) may query external public APIs to fetch data, but no personal user data is sent.

***

**Need Help?**
Check out the [Issues](https://github.com/iam-sandipmaity/SnapTools/issues) page to report bugs or request features.

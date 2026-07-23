# 🕵️‍♂️ Stego-Cipher: Secure Client-Side Image Steganography

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)

**Stego-Cipher** is a powerful, lightweight, and 100% client-side web application designed to conceal secret text messages within image files. By combining **Least Significant Bit (LSB) Steganography** with **XOR Stream Cipher Encryption**, this tool ensures that your hidden data remains virtually undetectable to the human eye and highly secure against unauthorized access.

Built entirely with Vanilla JavaScript and the HTML5 Canvas API, Stego-Cipher requires zero server interactions. Your data never leaves your device, guaranteeing absolute privacy.

---

## ✨ Comprehensive Feature List

### 🛡️ Security & Privacy Core
* **Zero-Server Architecture:** All processing happens locally in your browser. There are no API calls, no database logs, and no external servers. Once you close the tab, your session is gone forever.
* **Double-Layered Protection:** The tool doesn't just hide the text; it encrypts the payload using a custom XOR cipher based on a user-defined password before embedding it into the image pixels.
* **Lossless Export:** Automatically forces downloads in `.PNG` format to prevent lossy compression algorithms (like JPEG) from destroying the hidden pixel data.

### 💻 User Experience & Interface
* **Immersive Cyberpunk Aesthetic:** A visually striking, futuristic UI design that makes encoding and decoding an engaging experience.
* **Global Accessibility:** Native support for 20 different languages, featuring a dynamic layout system that flawlessly handles Right-To-Left (RTL) languages like Arabic and Hebrew.
* **Drag & Drop Functionality:** Seamlessly drag and drop your carrier images directly into the workspace.
* **Live Capacity Tracking:** Real-time calculation of the image's maximum byte capacity versus your current message length. It visually warns you if your text exceeds the physical limit of the image.
* **One-Click Utilities:** Integrated "Copy to Clipboard" for decoded messages and quick password visibility toggles.

---

## 🧠 Under the Hood: How It Works

Stego-Cipher leverages the **HTML5 Canvas API** to manipulate images at the microscopic level. Here is the technical breakdown of the pipeline:

1. **XOR Encryption:** When you input a message and a password, the tool converts both strings into binary. It then applies an XOR bitwise operation, scrambling the original message based on the password's key stream.
2. **Pixel Manipulation (LSB):** Digital images are composed of pixels, each containing Red, Green, Blue, and Alpha (RGBA) values. Stego-Cipher modifies only the *Least Significant Bit* (the lowest value bit) of the RGB channels.
3. **Data Embedding:** The encrypted binary message is distributed sequentially across these LSBs. Because only the lowest bit is altered, the color change is imperceptible to the human eye (e.g., an RGB value changing from `255, 255, 255` to `254, 255, 255`).
4. **Extraction:** The decoder reverses this process, reading the LSBs to reassemble the encrypted binary string, and then applying the XOR cipher with the provided password to reveal the original text.

---

## 🎯 Primary Use Cases

* **Privacy Advocates:** Communicate sensitive information securely over public or unencrypted channels.
* **Digital Watermarking:** Embed ownership data, copyright information, or hidden signatures directly into your artwork or photographs.
* **Cybersecurity Enthusiasts & CTFs:** An excellent practical tool for Capture The Flag (CTF) challenges and learning the fundamentals of cryptography and steganography.
* **Journalists & Whistleblowers:** Bypass censorship and bypass digital surveillance by hiding plain text in seemingly innocuous everyday images.

---

## 🚀 Getting Started

Since Stego-Cipher is a static, client-side application, installation is incredibly simple. You do not need Node.js, Python, or any local server environments.

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/stego-cipher.git](https://github.com/yourusername/stego-cipher.git)

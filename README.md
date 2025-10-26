# 🔐 Password Manager

A simple and secure **Password Manager** built using **Python** and **Tkinter**.  
This application allows you to **store**, **generate**, and **retrieve** passwords for your online accounts safely — all from a user-friendly interface.

---

## ✨ Features

✅ **Add New Passwords** – Save website credentials (Website, Email/Username, Password) securely in a local JSON file.  
✅ **Generate Strong Passwords** – Automatically create random, secure passwords with letters, numbers, and symbols.  
✅ **Copy to Clipboard** – Generated passwords are copied automatically for convenience.  
✅ **Search Functionality** – Retrieve saved credentials instantly by entering a website name.  
✅ **Persistent Storage** – Data is saved in `data.json` and remains available across sessions.

---

## 🖼️ User Interface

The app uses **Tkinter** for its GUI, featuring:
- A clean layout with labeled input fields  
- Buttons for password generation, saving, and searching  
- A logo image displayed at the top (`logo.png`)

---

## 📁 Project Structure

📂 PasswordManager/
│
├── main.py # Main application script
├── logo.png # App logo displayed in the interface
└── data.json # Auto-generated data file storing credentials


---

## ⚙️ Installation & Setup

1️⃣ Clone the Repository

git clone https://github.com/yourusername/password-manager.git
cd password-manager

2️⃣ Install Dependencies

Make sure Python 3.x is installed, then install the required library:

pip install pyperclip


Note: tkinter, json, and random are part of the Python Standard Library.
3️⃣ Run the Application
python main.py 

🧩 How It Works

Enter the Website name and your Email/Username.

Click Generate Password to create a random, secure password.

Click Add to save the credentials into data.json.

To find saved credentials, type the website name and click Search.

👩‍💻 Author

Sanjana Patra
📧 Sanjanapatra15@gmail.com

⭐ If you like this project, consider giving it a star on GitHub!
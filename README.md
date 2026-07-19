<div align="center">

# 🤖 NISA
### Network Inventory & Stock Assistant

AI-powered inventory management assistant built with **n8n**, **OpenAI**, **MySQL**, **Telegram**, and **Laravel**.

![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n)
![OpenAI](https://img.shields.io/badge/OpenAI-AI-10A37F?style=for-the-badge&logo=openai)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql)
![Laravel](https://img.shields.io/badge/Laravel-Backend-FF2D20?style=for-the-badge&logo=laravel)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram)

</div>

---

# 📖 About

NISA (**Network Inventory & Stock Assistant**) is an AI-powered inventory assistant designed to simplify network equipment management.

Users can interact naturally through Telegram, while NISA understands requests, retrieves inventory information, validates stock, and generates structured responses.

The workflow is built using **n8n**, **OpenAI**, **MySQL**, and integrates with a **Laravel Inventory System**.

---

# ✨ Features

- 📦 Inventory Management
- 🔍 Search Inventory
- 📊 Stock Checking
- ➕ Stock In
- ➖ Stock Out
- 📝 Update Item Information
- 📂 Inventory Listing
- 🤖 AI Natural Language Understanding
- 📜 Activity Logging
- 💬 Telegram Integration
- ⚡ Real-time Database Synchronization

---

# 🏗 Architecture

```text
Telegram User
      │
      ▼
Telegram Trigger
      │
      ▼
AI Agent (OpenAI)
      │
      ├───────────────┐
      ▼               ▼
 MySQL SELECT      Build Update
      │               │
      ▼               ▼
 Laravel Database Update
      │
      ▼
 Activity Logs
      │
      ▼
 Telegram Reply
```

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|----------|
| n8n | Workflow Automation |
| OpenAI | Natural Language Processing |
| MySQL | Inventory Database |
| Laravel | Inventory Web Application |
| Telegram Bot | User Interface |
| JavaScript | Workflow Logic |

---

# 📂 Workflow Overview

The workflow consists of several modules:

- Telegram Trigger
- AI Agent
- Inventory Search
- Inventory Validation
- SQL Builder
- Database Update
- Activity Logger
- Telegram Reply

---

# 📌 Supported Commands

Example commands:

```
cek stok kabel utp

cari switch 24 port

ambil 2 kabel utp

tambah stok router 5 unit

lihat semua barang

update lokasi router ke gudang B
```

---

# 📋 AI Capabilities

NISA understands natural language including:

- Search inventory
- Check stock
- Update stock
- Edit inventory information
- Multi-item requests
- Validation
- Error handling
- Inventory summaries

---

# 🔒 Security

Sensitive information is **NOT** included in this repository.

Excluded items:

- OpenAI API Keys
- Telegram Bot Tokens
- Database Passwords
- Environment Variables
- n8n Encryption Keys

Only internal n8n credential references are stored inside exported workflows.

---

# 🚀 Installation

Clone repository

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Import the workflow into n8n.

Configure credentials:

- OpenAI
- Telegram
- MySQL

Update your environment variables.

Activate the workflow.

---

# 📁 Repository Structure

```
├── workflow.json
├── README.md
```
---

# 🤝 Contributing

Pull requests are welcome.

If you have suggestions or improvements, feel free to open an Issue.

---

# 📄 License

This project is licensed under the MIT License.

---

<div align="center">

Made with ❤️ using

n8n • OpenAI • Laravel • MySQL • Telegram

</div>

# 🧠 AskYourDB

AskYourDB is an **AI-powered RAG (Retrieval-Augmented Generation)** backend system that lets you query your own database using **natural language**.  
It combines the power of **MongoDB**, **Gemini**, **Pinecone**, and **Groq** to deliver context-aware, intelligent responses from your data.

---

## 🚀 Features

- 🗄️ **MongoDB Integration** – Store and manage structured data  
- 🧩 **Gemini Embeddings** – Convert data into vector representations  
- 📦 **Pinecone Vector DB** – Store and retrieve semantic embeddings  
- ⚡ **Groq API** – Generate natural language responses at lightning speed  
- 🔐 **Environment Configurable** – Secure `.env` for API keys and credentials  
- 🧠 **RAG Pipeline** – Retrieve, augment, and generate accurate answers  

---

## 🛠️ Tech Stack

- **Runtime:** Node.js  
- **Framework:** Express.js  
- **Database:** MongoDB  
- **Vector DB:** Pinecone  
- **Embedding Model:** Gemini API  
- **LLM:** Groq API  

---

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/ankitkumarbarik/AskYourDB.git
cd AskYourDB
npm install
```

Create a `.env` file in the root directory and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=your_pinecone_environment
PINECONE_INDEX_NAME=your_index_name
DEBUG=false
```

---

## ▶️ Run the Server

```bash
npm run dev
```
or
```bash
node server.js
```

Server will start at:  
👉 `http://localhost:5000`

---

## 💡 How It Works

1. User sends a **natural language query** (e.g. “Show me all users from Delhi”).  
2. The query is **embedded using Gemini** → vector format.  
3. **Pinecone** retrieves similar vectors / context from stored data.  
4. **Groq API** generates a natural, human-like response using that context.  
5. The answer is returned to the user in real time.

---

## 🧰 Future Improvements

- Add authentication (JWT-based)
- Frontend integration with React
- Advanced analytics and query tracking
- Multi-database support (PostgreSQL, MySQL)

---

## 👨‍💻 Author

**Ankit Barik**  
💬 Passionate about AI + Backend Development  
📧 [ankitbarik.dev@gmail.com]

---

### ⭐ Show some love

If you like this project, give it a ⭐ on GitHub!  
Let's make querying your database as easy as talking to a friend 🚀

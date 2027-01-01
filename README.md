# MediLens

<p align="center">
  <img src="client/public/logo192.png" alt="MediLens Logo" width="80" />
</p>

<p align="center">
  <b>AI-powered medical chat assistant</b><br/>
  Modern, responsive, and built with React and Express.
</p>

---

## ✨ Features
- **Google login** & secure authentication
- **Chat with AI** for health consultations, medicine analysis, and symptom checking
- **Persistent chat history** (like ChatGPT)
- **Share or download chats** (clipboard, .txt)
- **Dark/light mode** toggle
- **Responsive, professional UI**

---

## 🛠️ Tech Stack
- React (frontend)
- Node.js + Express (backend, runs on port **5001**)
- Perplexity Sonar (`sonar-pro`) for chat answers
- Google Cloud Vision to read text from uploaded images
- MongoDB (database)
- JWT authentication
- Modern CSS (flexbox, grid, CSS variables)
- React Context API

---

## ⚡ Quick Start
```bash
# Clone the repo
$ git clone https://github.com/abhinavsavarni/medilens.git

# Start the client
$ cd medilens/client
$ npm install
$ npm start

# Start the server (in another terminal)
$ cd ../server
$ npm install
$ node index.js
```
- The server runs on [http://localhost:5001](http://localhost:5001) and needs a `server/.env` with `MONGO_URI`, `JWT_SECRET`, `PPLX_API_KEY`, `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, plus Google Cloud credentials for image uploads.
- The client runs on [http://localhost:3000](http://localhost:3000)

---

> MediLens is a demo project, not medical advice.

## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License
[MIT](./LICENSE)

---

## 👤 Author
**abhinav savarni**  
[GitHub @abhinavsavarni](https://github.com/abhinavsavarni)

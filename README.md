<a name="readme-top"></a>

<br />
<div align="center">
  <a href="https://github.com/priyanshubh/nexchat">
    <img src="https://cdn-icons-png.flaticon.com/512/1041/1041916.png" alt="NexChat Logo" width="80" height="80">
  </a>

  <h3 align="center">NexChat</h3>

  <p align="center">
    Real-time Collaboration & Group Messaging Platform
    <br />
    <br />
    <a href="https://github.com/priyanshubh/nexchat">View Code</a>
    ·
    <a href="https://github.com/priyanshubh/nexchat/issues">Report Bug</a>
    ·
    <a href="https://github.com/priyanshubh/nexchat/issues">Request Feature</a>
  </p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Next.js_15-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white" alt="Socket.io" />
  <!-- <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" /> -->
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
</div>

<br />

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#-about-the-project">About The Project</a></li>
    <li><a href="#-key-features">Key Features</a></li>
    <li><a href="#-tech-stack">Tech Stack</a></li>
    <li><a href="#-architecture">Architecture</a></li>
    <li><a href="#-folder-structure">Folder Structure</a></li>
    <li><a href="#-getting-started">Getting Started</a></li>
    <li><a href="#-setup-frontend">Setup Frontend</a></li>
    <li><a href="#-setup-backend">Setup Backend</a></li>
    <li><a href="#-contributing">Contributing</a></li>
  </ol>
</details>

---

## 🤖 About The Project

**NexChat** is a scalable, real-time messaging application designed for modern collaboration. It bridges a high-performance **Next.js 15** frontend with a robust **Express** backend, powered by **Socket.io** for instant communication.
<!-- 
To ensure scalability and reliability, NexChat leverages **Redis** for efficient message caching/adapter usage and **Kafka** for handling high-throughput data streams, making it suitable for growing user bases. -->

---

## 🔥 Key Features

- **💬 Real-Time Messaging**
  Instant peer-to-peer and group messaging powered by **Socket.io**.
<!-- 
- **🚀 Scalable Architecture**
  Utilizes **Redis Adapter** for socket scaling and **Kafka** for message queuing and persistence. -->

- **🔐 Secure Authentication**
  Frontend protected via **NextAuth.js** (OAuth/Credentials) and backend secured with custom JWT Middleware.

- **👥 Group Management**
  Create, edit, and delete chat groups with easy user invitations (`ChatGroupController`).

- **📱 Responsive UI**
  Mobile-first design using **Tailwind CSS v4** and **Shadcn UI** components for a seamless experience across devices.

- **💾 Persistent Data**
  Messages and groups stored in **PostgreSQL** via **Prisma ORM**, ensuring data integrity.

---

## ⚙️ Tech Stack

### Frontend (`nexchat_front`)
| Tech | Description |
| :--- | :--- |
| **Next.js 15** | App Router, Server Actions, and React 19. |
| **NextAuth.js** | Secure authentication management. |
| **Tailwind 4** | Latest utility-first CSS engine. |
| **Shadcn UI** | Accessible UI primitives (Radix based). |
| **Socket.io Client** | Real-time bidirectional event communication. |

### Backend (`server`)
| Tech | Description |
| :--- | :--- |
| **Express.js** | REST API framework for Node.js. |
| **Socket.io** | WebSocket server with Redis Streams adapter. |
| **Prisma** | Modern ORM for PostgreSQL. |
<!-- | **Redis** | High-performance caching and Pub/Sub. |
| **Apache Kafka** | Distributed event streaming platform. | -->

---

## 📂 Folder Structure

```text
nexchat/
├── nexchat_front/        # Frontend Application
│   ├── src/app/          # Next.js App Router
│   ├── src/components/   # UI & Chat Components
│   ├── src/lib/          # Socket config & utils
│   └── src/actions/      # Server Actions
│
└── server/               # Backend API
    ├── src/config/       # DB Config
    ├── src/controllers/  # API Logic (Auth, Groups)
    ├── src/socket.ts     # Socket.io Logic
    └── prisma/           # Database Schema

```

---

## 🧰 Getting Started

Follow these steps to set up the entire system locally.

### Prerequisites

* **Node.js** (v20+)
* **PostgreSQL** Database
<!-- * **Redis** Instance -->
<!-- * **Kafka** Cluster (e.g., Upstash or local) -->

---

### 🖥️ Setup Frontend

1. **Navigate to frontend**
```bash
cd nexchat_front

```


2. **Install dependencies**
```bash
npm install

```


3. **Environment Variables**
Create a `.env.local` file:
```env
NEXTAUTH_SECRET="your_secret"
NEXT_PUBLIC_BACKEND_URL="http://localhost:8000"

```


4. **Run Development Server**
```bash
npm run dev

```



---

### ⚙️ Setup Backend

1. **Navigate to server**
```bash
cd server

```


2. **Install dependencies**
```bash
npm install

```


3. **Environment Variables**
Create a `.env` file:
```env
PORT=8000
DATABASE_URL="postgresql://user:pass@localhost:5432/nexchat"
JWT_SECRET="your_jwt_secret"

```


4. **Database Migration**
```bash
npx prisma migrate dev

```


5. **Run Server**
```bash
npm run dev

```



---

## 🔧 Contributing

Contributions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewFeature`)
3. Commit your Changes (`git commit -m 'Add NewFeature'`)
4. Push to the Branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 🚀 Follow Me

<div align="center">
<a href="https://github.com/priyanshubh">
<img src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="https://linkedin.com/in/priyanshu-bharti">
<img src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://priyanshubharti.vercel.app">
<img src="https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
</a>
</div>

<br />
<p align="center">Built with ❤️ by <a href="https://github.com/priyanshubh">Priyanshu Bharti</a></p>


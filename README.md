# 📝 Blog App – React.js & Appwrite

A modern, responsive, and user-friendly Blog Application built using **React.js** and **Appwrite**. This application allows users to create, read, update, and delete blog posts with secure authentication and image storage.

## 🚀 Project Overview

The Blog App is a full-stack web application designed to provide users with a platform to share their thoughts, publish articles, and manage blog content. It uses Appwrite as the backend service for authentication, database management, and file storage.

## ✨ Features

- 🔐 User Registration and Login
- 📝 Create and Publish Blog Posts
- ✏️ Edit Existing Blog Posts
- 🗑️ Delete Blog Posts
- 📖 View and Read Blog Articles
- 🖼️ Upload and Manage Blog Images
- 🔒 Secure User Authentication
- ⚡ State Management using Redux Toolkit
- 🧭 Navigation using React Router DOM
- 📱 Responsive User Interface

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend Development |
| JavaScript | Application Logic |
| Appwrite | Backend Services |
| Redux Toolkit | State Management |
| React Router DOM | Navigation |
| HTML5 | Structure |
| CSS3 / Tailwind CSS | Styling |
| Vite | Development Build Tool |
| Git & GitHub | Version Control |

## 📂 Project Structure

```text
Blog-App/
│
├── public/
├── src/
│   ├── appwrite/
│   ├── assets/
│   ├── components/
│   ├── conf/
│   ├── pages/
│   ├── store/
│   ├── App.jsx
│   └── main.jsx
│
├── .env.sample
├── package.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to Project Folder

```bash
cd Blog-App
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add your Appwrite credentials:

```env
VITE_APPWRITE_URL=your_appwrite_endpoint
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_COLLECTION_ID=your_collection_id
VITE_APPWRITE_BUCKET_ID=your_bucket_id
```

### 5. Run the Application

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🔑 Appwrite Configuration

1. Create an Appwrite account.
2. Create a new Appwrite project.
3. Configure Authentication.
4. Create a Database and Collection.
5. Configure the required document attributes.
6. Create a Storage Bucket for blog images.
7. Add your Appwrite credentials to the `.env` file.

## 🎯 Learning Outcomes

- Practical experience with React.js.
- Understanding of component-based architecture.
- Implementing CRUD operations.
- Integrating Appwrite backend services.
- Managing application state with Redux Toolkit.
- Implementing authentication and protected routes.
- Working with Git and GitHub.

## 🔮 Future Enhancements

- Like and comment functionality.
- Search and filter blog posts.
- User profile management.
- Rich text editor.
- Dark and light theme.
- Blog categories and tags.

## 👨‍💻 Developer

**Vishal Shivaji Hiwale**

- GitHub: https://github.com/9370vishal
- LinkedIn: https://www.linkedin.com/in/vishal-hiwale-11a25a323

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

---

**Built with ❤️ using React.js and Appwrite.**

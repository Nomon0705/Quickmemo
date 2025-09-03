<div align="center">
  <img width="60" src="./public/icons/quikmemo-mark-logo.svg" alt="Quikmemo logo">
  <h1>Quikmemo</h1>
  <p>The ultimate note-taking application</p>
</div>

---

## 🌟 Overview

**Quikmemo** is a powerful and user-friendly note-taking app designed to help you capture ideas, manage tasks, and stay organized. Ideal for students, writers, professionals, and anyone who needs a streamlined way to take notes.

🔗 **Live Demo:** [https://quikmemo.vercel.app/](https://quikmemo.vercel.app/)

---

## 🧰 Tech Stack

- **Framework:** [Next.js (App Router)](https://nextjs.org/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Authentication:** [Auth.js (NextAuth)](https://authjs.dev/)
  - [bcrypt.js](https://github.com/dcodeIO/bcrypt.js) – Password hashing
  - [Zod](https://zod.dev/) – Schema validation
  - [React Hook Form](https://react-hook-form.com/) – Form management
- **Database:** [MongoDB](https://mongodb.com/)
  - [Prisma](https://prisma.io/) – Type-safe ORM
- **Editor:** [Tiptap](https://tiptap.dev/) – Rich text editing
- **Email Service:**
  - [Resend](https://resend.com/) – Email notifications & password resets
  - [React Email](https://react.email/) – Email template creation
- **Animations:** [Framer Motion](https://motion.dev/)
- **PWA:** [next-pwa](https://github.com/shadowwalker/next-pwa)
- **Analytics:** [Umami Analytics](https://umami.is/)
- **Testing:**
  - [Vitest](https://vitest.dev/)
  - [React Testing Library](https://testing-library.com/)
- **Icons:** [Lucide Icons](https://lucide.dev/)
- **Deployment:** [Vercel](https://vercel.com/)

---

## ✨ Features

### ✅ Authentication
- [x] Sign up, Login & Logout
- [x] Email verification
- [x] Password reset
- [x] OAuth via Google, GitHub, Twitter
- [x] Secure token/session handling
- [ ] Edit user profile (Coming soon)

### ✅ Note Management
- [x] Create, edit, and delete notes
- [x] Archive, favorite, and restore notes
- [x] Store notes securely in database

### ✅ User Experience
- [x] Full-text search (title, content, tags)
- [x] Dark/light theme toggle
- [x] Rich text editor with Tiptap
- [x] PWA support for mobile usage
- [x] Analytics with Umami
- [ ] Web animations (Coming soon)
- [ ] Offline access (Coming soon)
- [ ] Media embeds (Coming soon)

> **Legend:**  
> ✅ = Completed  
> ⏳ = In progress  
> ❌ = Not yet implemented  

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/frankiefab100/quikmemo.git
cd quikmemo

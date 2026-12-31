# 🎨 ArtinaSale

### Handcrafted Art. Timeless Stories. Extraordinary Creations.

ArtinaSale is a full-stack handcrafted marketplace designed to connect artisans with people who appreciate unique, meaningful, and beautifully crafted products.

The platform brings together artisan storytelling, curated product collections, immersive 3D experiences, and modern web technology to create an engaging digital experience for discovering handcrafted creations.

🔗 **Live Website:** [https://artinasale.vercel.app](https://artinasale.vercel.app/)

📂 **Source Code:** [GitHub Repository](https://github.com/zaidKamboo/artinasale)

---

## ✨ Overview

ArtinaSale is built around the idea that every handcrafted product has a story behind it.

Instead of presenting products as ordinary catalogue items, the platform focuses on showcasing the creativity, craftsmanship, materials, and stories of the artisans who create them.

The application combines a modern React frontend with a Node.js and Express backend, MongoDB data persistence, Cloudinary media storage, and immersive 3D visual elements.

---

## 🚀 Key Features

### 🛍️ Product Discovery & Collection
- Explore curated handcrafted product collections.
- Browse products with detailed descriptions.
- View product pricing and availability.
- Explore product categories.
- View detailed product information.
- Interactive product image galleries.
- Product materials, dimensions, and care information.
- Artisan stories associated with individual creations.

### 👨‍🎨 Artisan & Seller Experience
- Create and showcase handcrafted products.
- Upload multiple product images.
- Add product descriptions and pricing.
- Specify product categories and stock quantities.
- Add artisan information and craftsmanship stories.
- Update existing product information.
- Manage products associated with user profiles.

### 🔐 Authentication & User Management
- User registration and login.
- JWT-based authentication.
- Cookie-based session management.
- Protected user operations.
- Password hashing with bcrypt.
- Profile information management.
- Secure profile update operations.

### 👤 User Profiles
- View individual user profiles.
- Update profile information.
- Upload and update profile pictures.
- Add profile biography.
- Display products associated with a user.

### ☁️ Cloud Media Management
- Cloudinary integration.
- Product image uploads.
- Profile image uploads.
- Multiple image handling.
- Remove obsolete product images from Cloudinary when updating products.

### 📩 Contact & Communication
- Contact form submission.
- Store customer inquiries.
- Associate inquiries with authenticated users when available.
- Backend validation for required contact details.

### 🌌 Immersive 3D Experience
- Interactive 3D visual scenes.
- Custom 3D components using Three.js.
- React Three Fiber integration.
- Drei utilities for 3D development.
- Post-processing effects.
- Animated visual storytelling.

### 🎬 Motion & User Experience
- Framer Motion animations.
- GSAP-based animation workflows.
- Lenis smooth scrolling.
- Interactive navigation.
- Animated page transitions and UI elements.
- Loading indicators and feedback notifications.
- Responsive layouts.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Styling | Tailwind CSS 4 |
| State Management | Redux Toolkit, React Redux |
| Routing | React Router |
| HTTP Client | Axios |
| Animation | Framer Motion, GSAP |
| Smooth Scrolling | Lenis |
| 3D Graphics | Three.js, React Three Fiber, Drei |
| 3D Post-processing | React Three Postprocessing |
| File Upload UI | React Dropzone |
| Notifications | React Toastify |
| Icons | React Icons |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Image Storage | Cloudinary |
| File Uploads | Multer, Multer Storage Cloudinary |
| Deployment | Vercel (Frontend), Render (Backend) |

---

## 🏗️ Application Architecture

ArtinaSale follows a client-server architecture with separate frontend and backend applications.

```text
                     ┌─────────────────────┐
                     │        User         │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │   React Frontend    │
                     │   Vite + Tailwind   │
                     │   Three.js + GSAP   │
                     └──────────┬──────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │   Express Backend  │
                     │     REST APIs       │
                     └──────────┬──────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
       ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
       │   MongoDB   │   │ Cloudinary  │   │ JWT Auth    │
       │             │   │             │   │             │
       │ Users       │   │ Product     │   │ Protected   │
       │ Products    │   │ Images      │   │ Operations  │
       │ Contacts    │   │ Avatars     │   │             │
       └─────────────┘   └─────────────┘   └─────────────┘
```

---

## 📁 Project Structure

```text
artinasale/
│
├── backend/
│   ├── config/
│   │   ├── cloudinary.js
│   │   ├── db.js
│   │   └── multer.js
│   │
│   ├── controllers/
│   │   ├── contact.controller.js
│   │   ├── product.controller.js
│   │   └── user.controller.js
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   └── multer.middleware.js
│   │
│   ├── models/
│   │   ├── contact.model.js
│   │   ├── product.model.js
│   │   ├── review.model.js
│   │   └── user.model.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── contact.routes.js
│   │   ├── product.routes.js
│   │   └── profile.routes.js
│   │
│   ├── utils/
│   │   └── generateToken.js
│   │
│   ├── app.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   ├── featured-artisans/
│   │   ├── products/
│   │   └── 3D assets
│   │
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── home/
│   │   │   ├── products/
│   │   │   └── proflle/
│   │   │
│   │   ├── pages/
│   │   │   ├── auth/
│   │   │   ├── general/
│   │   │   ├── products/
│   │   │   └── profile/
│   │   │
│   │   ├── store/
│   │   │   ├── slices/
│   │   │   ├── selectors.js
│   │   │   └── store.js
│   │   │
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── index.html
│   └── package.json
│
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Ensure the following are installed:

- Node.js
- npm
- MongoDB database
- Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/zaidKamboo/artinasale.git

cd artinasale
```

### 2. Configure the Backend

```bash
cd backend

npm install
```

Create a `.env` file inside the `backend` directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Start the backend server:

The backend package currently does not define development or production start scripts. Until those scripts are added, use:

```bash
node app.js
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd frontend

npm install
```

The frontend API client is configured in:

```text
frontend/src/api/index.js
```

For local development, configure its backend URL as:

```javascript
import axios from "axios";

const BACKEND_HOST = axios.create({
  baseURL: "http://localhost:5000/api",
});

export default BACKEND_HOST;
```

Start the frontend:

```bash
npm run d
```

The Vite development server will provide the local application URL, typically:

```text
http://localhost:5173
```

---

## 🔌 API Overview

The backend exposes RESTful APIs for authentication, product management, user profiles, and contact inquiries.

### Authentication

Base route:

```text
/api/auth
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/logout` | Clear authentication cookie |

### Products

Base route:

```text
/api/products
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Retrieve all products |
| GET | `/api/products/:id` | Retrieve a product |
| GET | `/api/products/user-products/:userId` | Retrieve products by user |
| POST | `/api/products/create` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |

### User Profile

Base route:

```text
/api/profile
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/profile/me` | Retrieve authenticated user profile |
| PUT | `/api/profile/me` | Update authenticated user profile |

### Contact

Base route:

```text
/api/contact
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/contact` | Submit a contact inquiry |

---

## 🧩 Engineering Highlights

### Modular Backend Architecture

The backend separates application responsibilities into controllers, models, routes, middleware, and configuration modules.

### Product Image Lifecycle

Product images are uploaded through Multer and Cloudinary. During product updates, removed images are also deleted from Cloudinary.

### Authentication Middleware

Protected operations use authentication middleware to identify the currently authenticated user before allowing profile and product management actions.

### 3D Web Experiences

React Three Fiber and Three.js power immersive visual scenes, while Framer Motion and GSAP support motion-driven storytelling and interface interactions.

### Centralized Frontend State

Redux Toolkit manages application state across user, product, and loading-related features.

---

## 🔒 Security & Environment Configuration

Keep sensitive credentials outside source control.

Never commit:

- MongoDB connection strings.
- JWT secrets.
- Cloudinary API credentials.
- Private environment configuration.

Use environment variables and ensure `.env` files are excluded through `.gitignore`.

---

## 🌱 Future Enhancements

Potential improvements for future versions:

- Shopping cart and checkout workflow.
- Online payment gateway integration.
- Order history and order tracking.
- Wishlist and saved collections.
- Product ratings and review management.
- Advanced product search and filters.
- Artisan verification and dedicated artisan dashboards.
- Inventory notifications.
- Improved product recommendation experience.

---

## 👨‍💻 Author

**Zaid Kamboo**

Full Stack Developer | MERN Stack

- GitHub: [@zaidKamboo](https://github.com/zaidKamboo)
- Project Repository: [ArtinaSale](https://github.com/zaidKamboo/artinasale)
- Live Website: [artinasale.vercel.app](https://artinasale.vercel.app/)

---

## 📄 License

No repository-level open-source license is currently specified.

---

<p align="center">
  <strong>Crafted with ❤️ by Zaid Kamboo</strong>
  <br />
  <em>Every creation tells a story. Every artisan deserves a stage.</em>
</p>
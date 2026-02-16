# MERN Product Store — Backend Lesson (Beginner Friendly)

This lesson teaches students how to build the backend for a simple Product Store using **Node.js, Express, and MongoDB (Mongoose)**.

We will build a REST API that can:

* Create products
* Read products
* Update products
* Delete products

---

# 1️⃣ Create Project Folder

```bash
mkdir Backend
cd Backend
```

This creates the backend folder and moves into it.

---

# 2️⃣ Initialize Node Project

```bash
npm init -y
```

Creates **package.json** — the file that defines the Node project.

---

# 3️⃣ Install Dependencies

```bash
npm install express mongoose dotenv cors
npm install --save-dev nodemon
```

What each package does:

* **express** → web server framework
* **mongoose** → MongoDB database ODM
* **dotenv** → loads environment variables
* **cors** → allows frontend to access backend
* **nodemon** → auto‑restarts server during development

---

# 4️⃣ Enable ES Modules

Open **package.json** and add:

```json
"type": "module"
```

This allows us to use `import` instead of `require`.

---

# 5️⃣ Add Dev Script

In **package.json** replace scripts with:

```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js"
}
```

Now we can run:

```bash
npm run dev
```

---

# 6️⃣ Project Structure

Create folders and files:

```
Backend/
  config/
    db.js
  models/
    product.model.js
  controllers/
    product.controller.js
  routes/
    product.route.js
  server.js
  .env
```

---

# 7️⃣ MongoDB Connection (config/db.js)

```js
import mongoose from "mongoose";

// Function to connect to MongoDB database
export const connectDB = async () => {
  try {
    // mongoose.connect uses the URI from environment variables
    const conn = await mongoose.connect(process.env.MONGO_URI);

    // Log successful connection
    console.log(`MongoDB connected: ${conn.connection.host}`);
  } catch (error) {
    // Log error and stop app if DB fails
    console.error(error);
    process.exit(1);
  }
};
```

---

# 8️⃣ Product Model (models/product.model.js)

```js
import mongoose from "mongoose";

// Define the structure of a product document in MongoDB
const productSchema = new mongoose.Schema(
  {
    // Product name (required text)
    name: {
      type: String,
      required: true
    },

    // Product price (required number)
    price: {
      type: Number,
      required: true
    },

    // Product image URL (required text)
    image: {
      type: String,
      required: true
    }
  },
  {
    // Automatically adds createdAt and updatedAt fields
    timestamps: true
  }
);

// Create model from schema
const Product = mongoose.model("Product", productSchema);

// Export model so other files can use it
export default Product;
```

---

# 9️⃣ Controllers (controllers/product.controller.js)

```js
import Product from "../models/product.model.js";

// GET all products
export const getProducts = async (req, res) => {
  try {
    // Find all products in database
    const products = await Product.find();

    // Send products as JSON response
    res.status(200).json(products);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

// CREATE a product
export const createProduct = async (req, res) => {
  try {
    // Create product using request body data
    const product = await Product.create(req.body);

    // Return created product
    res.status(201).json(product);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

// UPDATE a product by ID
export const updateProduct = async (req, res) => {
  try {
    // Find product by ID and update fields
    const updated = await Product.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true }
    );

    res.status(200).json(updated);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

// DELETE a product by ID
export const deleteProduct = async (req, res) => {
  try {
    await Product.findByIdAndDelete(req.params.id);

    res.status(200).json({ message: "Product deleted" });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

---

# 🔟 Routes (routes/product.route.js)

```js
import express from "express";
import {
  getProducts,
  createProduct,
  updateProduct,
  deleteProduct
} from "../controllers/product.controller.js";

// Create router object
const router = express.Router();

// Route: GET /api/products
router.get("/", getProducts);

// Route: POST /api/products
router.post("/", createProduct);

// Route: PUT /api/products/:id
router.put("/:id", updateProduct);

// Route: DELETE /api/products/:id
router.delete("/:id", deleteProduct);

export default router;
```

---

# 1️⃣1️⃣ Server Setup (server.js)

```js
import express from "express";
import dotenv from "dotenv";
import cors from "cors";
import { connectDB } from "./config/db.js";
import productRoutes from "./routes/product.route.js";

// Load environment variables from .env file
dotenv.config();

// Create Express app
const app = express();

// Middleware: allows JSON in request body
app.use(express.json());

// Middleware: allows cross‑origin requests
app.use(cors());

// All product routes start with /api/products
app.use("/api/products", productRoutes);

// Port from environment or default 5000
const PORT = process.env.PORT || 5000;

// Connect to MongoDB database
connectDB();

// Start server
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

# 1️⃣2️⃣ Environment Variables (.env)

```
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

⚠️ Never commit `.env` to GitHub.

---

# 1️⃣3️⃣ Run Server

```bash
npm run dev
```

Expected terminal output:

```
MongoDB connected: ...
Server running on port 5000
```

---

# 1️⃣4️⃣ Test API (Thunder Client)

GET products:

```
GET http://localhost:5000/api/products
```

POST product:

```
POST http://localhost:5000/api/products
Content-Type: application/json

{
  "name": "Wireless Earbuds",
  "price": 199.99,
  "image": "https://image-url"
}
```

---

# ✅ Lesson Summary

Students learned:

* Node project setup
* Express server
* MongoDB connection
* Mongoose models
* MVC architecture
* REST API routes
* API testing

Backend complete ✅
# Mern-product-store-lesson

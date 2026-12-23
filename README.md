# 🛒 ShopBody | Collaborative Shopping List Application

ShopBody is a full-stack shopping list application that allows users to create and manage shopping lists, share them with others, and collaborate in real time. It also provides product management, purchase and payment tracking, monthly spending analytics, and price comparison.

## 📸 Project Screenshots

### 1. Shopping List Management

**Shopping Lists**  
View and manage all created and shared shopping lists in one place.

![Shopping Lists](pic/lists.png)

**Shopping List Details**  
View products, quantities, notes, and purchase status within a selected shopping list.

![Shopping List Details](pic/list.png)

**Create New List (Dark Mode)**  
Create a new shopping list from selected products and define quantities and optional notes before saving.

![Create New List](pic/new-list.png)

### 2. Purchase & Payment Tracking

**Members & Payment Breakdown**  
View list members with role permissions (`creator`, `edit`, `view`), total spending, and per-person payment distribution with percentage shares.

![Purchase and Payment Tracking](pic/pay-list.png)

**Price Entry Modal (Dark Mode)**  
Log optional item prices when marking a product as purchased, or skip price entry directly.

![Price Entry Modal](pic/price.png)

### 3. Product Management

**Product Pool**  
Browse the unified product pool, search items, filter by favorites, and add products to new or existing shopping lists.

![Product Pool](pic/product-pool.png)

**Favorite Products**  
Filter the product pool to show only favorited items (marked with filled heart icons) for quick multi-selection, with a toggle to return to all products.

![Favorite Products](pic/favorite.png)

**Product Categories**  
Filter and organize products through color-coded categories.

![Product Categories](pic/category.png)

### 4. User Profile & Analytics

**User Profile, Spending Trends & Price Analysis**  
View personal account information, summary metrics, monthly spending trend charts, and price comparison analysis.

![User Profile](pic/profile.png)

## 🛠️ Tech Stack

- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS
- **Backend:** Node.js, Next.js API Routes
- **Database:** PostgreSQL, Prisma ORM
- **Authentication:** NextAuth.js, bcryptjs
- **Real-Time Communication:** Socket.IO

## ✨ Key Features

- Shopping list creation and management with quantities and optional notes.
- List sharing with `view` and `edit` collaborator permissions.
- Real-time updates for shared list collaborators.
- Unified product pool, favorites, and color-coded category filtering.
- Purchase and individual payment tracking with percentage breakdowns.
- Optional price logging modal when completing purchases.
- Monthly spending trend charts and price comparison analysis.
- Light & Dark mode support across the interface.

## 💻 Technical Highlights

- Developed REST API endpoints for application operations.
- Designed relational database models using PostgreSQL and Prisma ORM.
- Implemented authentication and owner/collaborator-based authorization.
- Integrated Socket.IO with a custom Next.js server for real-time collaboration.
- Implemented purchase history, activity logging, and spending/price analytics.

## 👩‍💻 Project Information

ShopBody was individually developed as a full-stack application, covering frontend and backend development, database design, authentication, and real-time communication.

This repository serves as a project showcase. The source code is maintained separately and is not publicly available.

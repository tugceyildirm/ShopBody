# 🛒 ShopBody | Collaborative Shopping List Application

ShopBody is a full-stack application for creating shopping lists, sharing them with others, and collaborating in real time, with payment tracking and spending analytics.

> The application interface is in Turkish. This repository is a project showcase; the source code is maintained separately and is not publicly available.

## ✨ Key Features

- **Shared lists:** Create lists with quantities and notes, and share them with `view` or `edit` permissions.
- **Real-time collaboration:** Collaborators on a shared list receive updates in real time.
- **Product management:** A unified product pool with search, favorites, and color-coded categories.
- **Payment tracking:** Optional price logging at purchase time and a per-person breakdown with percentages.
- **Analytics:** Monthly spending trends and price comparison.
- **Light & dark mode** across the interface.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Backend | Node.js, Next.js API Routes |
| Database | PostgreSQL, Prisma ORM |
| Authentication | NextAuth.js, bcryptjs |
| Real-time | Socket.IO |

## 📸 Screenshots

### Shopping Lists

View all your own and shared lists in one place.

<img src="pic/lists.png" alt="Overview of shopping lists" width="600">

| List Details | Create New List (Dark Mode) |
|:---:|:---:|
| <img src="pic/list.png" alt="Items in a shopping list" width="320"> | <img src="pic/new-list.png" alt="Creating a new list" width="320"> |
| Products, quantities, notes, and purchase status | Set quantities and optional notes for selected products |

### Purchase & Payment Tracking

Members have one of three roles (`creator`, `edit`, `view`). Total spending is broken down per person.

<img src="pic/pay-list.png" alt="List members and payment breakdown" width="360">

When marking an item as purchased, you can log its price or skip that step.

<img src="pic/price.png" alt="Price entry dialog in dark mode" width="700">

### Product Management

| Product Pool | Favorites | Categories |
|:---:|:---:|:---:|
| <img src="pic/product-pool.png" alt="Product pool" width="250"> | <img src="pic/favorite.png" alt="Favorite products" width="250"> | <img src="pic/category.png" alt="Category filter" width="250"> |
| Search products and add them to new or existing lists | Show only favorites and select several at once | Filter by color-coded category |

### Profile & Analytics

Account summary and monthly spending trends. Price comparison becomes available once the same product has been purchased more than once.

<img src="pic/profile.png" alt="User profile with spending chart" width="600">

## 💻 Technical Highlights

- REST API endpoints for application operations.
- Relational data model designed with PostgreSQL and Prisma ORM.
- Authentication with owner/collaborator-based authorization.
- Socket.IO integrated with a custom Next.js server.
- Purchase history and activity logging.

## 👩‍💻 About

Developed individually, covering frontend, backend, database design, authentication, and real-time communication.

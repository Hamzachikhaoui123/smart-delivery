# SmartDelivery 🚚

**SmartDelivery** is a delivery management platform designed to simplify and optimize the delivery process by connecting customers, drivers, and administrators.

## 🚀 Tech Stack

### Backend
- **NestJS** – Node.js backend framework
- **TypeScript** – Programming language
- **Prisma ORM** – Database management
- **PostgreSQL** – Relational database
- **Docker & Docker Compose** – Containerization

## 📁 Project Structure

```text
SmartDelivery/
├── backend/
│   ├── prisma/
│   ├── src/
│   ├── test/
│   └── package.json
│
├── docker-compose.yml
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Docker Desktop
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Hamzachikhaoui123/smart-delivery.git

cd smart-delivery
```

### 2. Start the database

```bash
docker compose up -d
```

### 3. Install backend dependencies

```bash
cd backend
npm install
```

### 4. Configure environment variables

Create a `.env` file based on your project's environment configuration.

Configure your PostgreSQL database connection using `DATABASE_URL`.

### 5. Generate Prisma Client

```bash
npx prisma generate
```

### 6. Run database migrations

```bash
npx prisma migrate dev
```

### 7. Start the backend

Development mode:

```bash
npm run start:dev
```

Production mode:

```bash
npm run build
npm run start:prod
```

## 🗄️ Database

SmartDelivery uses PostgreSQL with Prisma ORM.

Database schema and models are defined in:

```text
backend/prisma/schema.prisma
```

## 🔐 Authentication & User Management

The backend includes user management and driver status management.

Driver statuses:

- `PENDING`
- `APPROVED`
- `SUSPENDED`

## 🛠️ Development

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## 📄 License

This project is currently under development.

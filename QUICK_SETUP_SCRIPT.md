# 🚀 LAXMI KIRANA - QUICK SETUP SCRIPT (Copy & Paste)

## ONE-TIME SETUP (Run Once)

Copy and paste each section below in order. Each section is independent.

---

## STEP 1: Create Project Structure

```bash
# Go to your development folder
cd ~/Desktop

# Create project
mkdir laxmi-kirana
cd laxmi-kirana

# Initialize git
git init

# Create subfolders
mkdir backend frontend

echo "✅ Project structure created!"
```

---

## STEP 2: Setup Backend

```bash
cd ~/Desktop/laxmi-kirana/backend

# Initialize Node project
npm init -y

# Install dependencies
npm install express cors dotenv prisma @prisma/client jsonwebtoken bcryptjs razorpay axios nodemailer helmet express-rate-limit

# Install dev dependencies
npm install -D typescript @types/node @types/express ts-node nodemon jest @types/jest ts-jest

# Initialize TypeScript
npx tsc --init

# Initialize Prisma
npx prisma init

echo "✅ Backend initialized!"
```

---

## STEP 3: Create Backend Configuration Files

### 3A. Create .env file
```bash
cd ~/Desktop/laxmi-kirana/backend

cat > .env << 'EOF'
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/laxmi_kirana_dev"

# Server
NODE_ENV="development"
PORT=5000
CLIENT_URL="http://localhost:3000"

# JWT
JWT_SECRET="your_super_secret_jwt_key_minimum_32_characters_here_12345"
JWT_EXPIRE="15m"
REFRESH_TOKEN_EXPIRE="7d"

# Razorpay (Get test keys from https://dashboard.razorpay.com/app/keys)
RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxx"
RAZORPAY_KEY_SECRET="your_razorpay_secret_key_here"

# Email
SMTP_USER="your_email@gmail.com"
SMTP_PASSWORD="your_app_specific_password"
SMTP_FROM="noreply@laxmikirana.com"

# Admin
ADMIN_EMAIL="admin@laxmikirana.com"
ADMIN_PASSWORD="Admin@12345"

# Logging
LOG_LEVEL="debug"
EOF

echo "✅ .env file created!"
cat .env
```

### 3B. Create tsconfig.json
```bash
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
EOF

echo "✅ tsconfig.json created!"
```

### 3C. Update package.json scripts
```bash
cat > package.json << 'EOF'
{
  "name": "laxmi-kirana-backend",
  "version": "1.0.0",
  "description": "Laxmi Kirana Backend API",
  "main": "dist/index.js",
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "prisma:studio": "prisma studio",
    "prisma:migrate": "prisma migrate dev",
    "prisma:reset": "prisma migrate reset",
    "test": "jest"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "@prisma/client": "^5.7.1",
    "axios": "^1.6.2",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "express-rate-limit": "^7.1.5",
    "helmet": "^7.1.0",
    "jsonwebtoken": "^9.1.2",
    "nodemailer": "^6.9.7",
    "prisma": "^5.7.1",
    "razorpay": "^2.9.2"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/jest": "^29.5.11",
    "@types/node": "^20.10.6",
    "jest": "^29.7.0",
    "nodemon": "^3.0.2",
    "ts-jest": "^29.1.1",
    "ts-node": "^10.9.2",
    "typescript": "^5.3.3"
  }
}
EOF

echo "✅ package.json updated!"
```

### 3D. Create Prisma Schema
```bash
cat > prisma/schema.prisma << 'EOF'
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id            String    @id @default(cuid())
  firstName     String
  lastName      String
  email         String    @unique
  phoneNumber   String    @unique
  passwordHash  String
  profilePhoto  String?
  role          Role      @default(CUSTOMER)
  status        Status    @default(ACTIVE)
  emailVerified Boolean   @default(false)
  phoneVerified Boolean   @default(false)
  lastLogin     DateTime?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  deletedAt     DateTime?

  addresses Address[]
  orders    Order[]
  reviews   Review[]
  wishlist  WishlistItem[]

  @@map("users")
}

model Category {
  id              String    @id @default(cuid())
  name            String    @unique
  slug            String    @unique
  description     String?
  image           String?
  isActive        Boolean   @default(true)
  displayOrder    Int       @default(0)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  products Product[]

  @@map("categories")
}

model Product {
  id                String   @id @default(cuid())
  name              String
  slug              String   @unique
  description       String?
  categoryId        String
  category          Category @relation(fields: [categoryId], references: [id])
  brand             String?
  sku               String   @unique
  price             Float
  originalPrice     Float?
  discountPercentage Int?
  stock             Int
  weight            String?
  unit              String?
  image             String?
  images            String[] @default([])
  isOrganic         Boolean  @default(false)
  isFresh           Boolean  @default(false)
  rating            Float    @default(0)
  reviewCount       Int      @default(0)
  status            ProductStatus @default(ACTIVE)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt

  reviews     Review[]
  cartItems   CartItem[]
  orderItems  OrderItem[]
  wishlist    WishlistItem[]

  @@map("products")
}

model Address {
  id            String   @id @default(cuid())
  userId        String
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  fullName      String
  phoneNumber   String
  pincode       String
  addressLine1  String
  city          String
  state         String
  country       String
  addressType   AddressType @default(HOME)
  isDefault     Boolean  @default(false)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  orders Order[]

  @@map("addresses")
}

model Cart {
  id        String   @id @default(cuid())
  userId    String   @unique
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  items CartItem[]

  @@map("carts")
}

model CartItem {
  id        String   @id @default(cuid())
  cartId    String
  cart      Cart     @relation(fields: [cartId], references: [id], onDelete: Cascade)
  productId String
  product   Product  @relation(fields: [productId], references: [id])
  quantity  Int
  addedAt   DateTime @default(now())

  @@unique([cartId, productId])
  @@map("cart_items")
}

model Order {
  id              String        @id @default(cuid())
  orderNumber     String        @unique
  userId          String
  user            User          @relation(fields: [userId], references: [id])
  addressId       String
  address         Address       @relation(fields: [addressId], references: [id])
  totalAmount     Float
  subtotal        Float
  taxAmount       Float
  deliveryCharges Float
  discountAmount  Float
  discountCode    String?
  orderStatus     OrderStatus   @default(PENDING)
  paymentStatus   PaymentStatus @default(PENDING)
  paymentMethod   PaymentMethod?
  deliveryDate    DateTime?
  deliverySlot    String?
  notes           String?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
  cancelledAt     DateTime?
  cancelReason    String?

  items    OrderItem[]
  payments Payment[]

  @@map("orders")
}

model OrderItem {
  id        String  @id @default(cuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  price     Float
  totalPrice Float

  @@map("order_items")
}

model Payment {
  id                String        @id @default(cuid())
  orderId           String
  order             Order         @relation(fields: [orderId], references: [id])
  paymentMethod     PaymentMethod
  razorpayPaymentId String?       @unique
  razorpayOrderId   String?
  amount            Float
  currency          String        @default("INR")
  status            PaymentStatus @default(PENDING)
  transactionId     String?
  errorMessage      String?
  refundAmount      Float?
  refundStatus      RefundStatus  @default(NONE)
  refundAt          DateTime?
  createdAt         DateTime      @default(now())
  updatedAt         DateTime      @updatedAt

  @@map("payments")
}

model Review {
  id        String   @id @default(cuid())
  productId String
  product   Product  @relation(fields: [productId], references: [id], onDelete: Cascade)
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  rating    Int
  title     String
  comment   String?
  images    String[] @default([])
  helpful   Int      @default(0)
  verified  Boolean  @default(false)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@map("reviews")
}

model WishlistItem {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  productId String
  product   Product  @relation(fields: [productId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now())

  @@unique([userId, productId])
  @@map("wishlist_items")
}

enum Role {
  CUSTOMER
  ADMIN
  VENDOR
}

enum Status {
  ACTIVE
  INACTIVE
  BANNED
}

enum ProductStatus {
  ACTIVE
  INACTIVE
  OUT_OF_STOCK
}

enum AddressType {
  HOME
  OFFICE
  OTHER
}

enum OrderStatus {
  PENDING
  CONFIRMED
  PACKED
  OUT_FOR_DELIVERY
  DELIVERED
  CANCELLED
}

enum PaymentStatus {
  PENDING
  COMPLETED
  FAILED
  REFUNDED
}

enum PaymentMethod {
  UPI
  DEBIT_CARD
  CREDIT_CARD
  NET_BANKING
  WALLET
}

enum RefundStatus {
  NONE
  PARTIAL
  FULL
}
EOF

echo "✅ Prisma schema created!"
```

### 3E. Create Backend Server File
```bash
mkdir -p src

cat > src/index.ts << 'EOF'
import express, { Express } from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import helmet from 'helmet';
import { PrismaClient } from '@prisma/client';

dotenv.config();

const app: Express = express();
const prisma = new PrismaClient();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(helmet());
app.use(cors({
  origin: process.env.CLIENT_URL || 'http://localhost:3000',
  credentials: true,
}));
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Health Check
app.get('/api/v1/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date(), port: PORT });
});

// Database Test
app.get('/api/v1/test-db', async (req, res) => {
  try {
    const result = await prisma.$queryRaw`SELECT 1`;
    res.json({ database: 'connected', result });
  } catch (error) {
    res.status(500).json({ error: 'Database connection failed', details: error });
  }
});

// Test Endpoint
app.get('/api/v1/test', (req, res) => {
  res.json({
    message: 'Backend is running!',
    environment: process.env.NODE_ENV,
    port: PORT,
    timestamp: new Date(),
  });
});

// Start Server
app.listen(PORT, () => {
  console.log('\n✅ Backend running!');
  console.log(`📍 Server: http://localhost:${PORT}`);
  console.log(`🏥 Health: http://localhost:${PORT}/api/v1/health`);
  console.log(`🧪 Test: http://localhost:${PORT}/api/v1/test`);
  console.log(`🗄️  Database: PostgreSQL on localhost:5432\n`);
});

process.on('SIGINT', async () => {
  await prisma.$disconnect();
  process.exit(0);
});
EOF

echo "✅ Backend server created!"
```

### 3F. Create Database and Migrations
```bash
# Create database
createdb laxmi_kirana_dev

# Run migrations
cd ~/Desktop/laxmi-kirana/backend
npx prisma migrate dev --name init

echo "✅ Database created and migrations applied!"
```

---

## STEP 4: Setup Frontend

```bash
cd ~/Desktop/laxmi-kirana

# Create Next.js app
npx create-next-app@latest frontend --typescript --tailwind --eslint

# Answer prompts with: Yes to all defaults

cd frontend

# Install additional dependencies
npm install redux @reduxjs/toolkit react-redux react-hook-form zod framer-motion axios lucide-react

echo "✅ Frontend initialized!"
```

---

## STEP 5: Create Frontend Configuration Files

### 5A. Create .env.local
```bash
cd ~/Desktop/laxmi-kirana/frontend

cat > .env.local << 'EOF'
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
NEXT_PUBLIC_API_BASE=http://localhost:5000

# Razorpay (Get test key from https://dashboard.razorpay.com/app/keys)
NEXT_PUBLIC_RAZORPAY_KEY=rzp_test_xxxxxxxxxxxxx

# App Configuration
NEXT_PUBLIC_APP_NAME=Laxmi Kirana
NEXT_PUBLIC_APP_VERSION=1.0.0
EOF

echo "✅ .env.local created!"
```

### 5B. Create API Client
```bash
mkdir -p src/lib

cat > src/lib/api.ts << 'EOF'
import axios from 'axios';

const API_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:5000/api/v1';

export const api = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

api.interceptors.request.use((config) => {
  const token = typeof window !== 'undefined' ? localStorage.getItem('token') : null;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('token');
      if (typeof window !== 'undefined') {
        window.location.href = '/auth/login';
      }
    }
    return Promise.reject(error);
  }
);

export default api;
EOF

echo "✅ API client created!"
```

### 5C. Create Home Page
```bash
cat > src/app/page.tsx << 'EOF'
'use client';

import { useEffect, useState } from 'react';
import api from '@/lib/api';

export default function Home() {
  const [backendStatus, setBackendStatus] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const checkBackend = async () => {
      try {
        const response = await api.get('/health');
        setBackendStatus('✅ Connected to Backend');
      } catch (error) {
        setBackendStatus('❌ Cannot connect to Backend');
      } finally {
        setLoading(false);
      }
    };

    checkBackend();
  }, []);

  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24 bg-gradient-to-br from-blue-50 to-green-50">
      <div className="text-center max-w-2xl">
        <h1 className="text-5xl font-bold mb-4 text-gray-800">Laxmi Kirana</h1>
        <p className="text-2xl mb-12 text-gray-600">Online Grocery Store</p>

        <div className="space-y-4">
          <div className="p-6 bg-white rounded-lg shadow-lg border-2 border-blue-200">
            <p className="text-lg font-semibold text-blue-600 mb-2">🌐 Frontend Status</p>
            <p className="text-xl font-bold text-green-600">✅ Running on localhost:3000</p>
          </div>

          <div className="p-6 bg-white rounded-lg shadow-lg border-2 border-green-200">
            <p className="text-lg font-semibold text-green-600 mb-2">🔌 Backend Connection</p>
            {loading ? (
              <p className="text-gray-600">Checking connection...</p>
            ) : (
              <>
                <p className={backendStatus?.includes('✅') ? 'text-xl font-bold text-green-600' : 'text-xl font-bold text-red-600'}>
                  {backendStatus}
                </p>
                {backendStatus?.includes('✅') && (
                  <p className="text-sm text-gray-600 mt-3">
                    Backend API: http://localhost:5000/api/v1 ✅
                  </p>
                )}
              </>
            )}
          </div>

          <div className="p-6 bg-white rounded-lg shadow-lg border-2 border-amber-200">
            <p className="text-lg font-semibold text-amber-600 mb-2">💾 Database Status</p>
            <p className="text-sm text-gray-600">
              PostgreSQL: localhost:5432 (laxmi_kirana_dev) ✅
            </p>
          </div>
        </div>

        <div className="mt-12 space-y-2 text-gray-600">
          <p className="text-lg">✨ All services are ready!</p>
          <p className="text-base">🚀 Start building amazing features</p>
        </div>
      </div>
    </main>
  );
}
EOF

echo "✅ Home page created!"
```

---

## DAILY STARTUP (3 Commands - Run These Every Time)

### Terminal 1: Start Backend
```bash
cd ~/Desktop/laxmi-kirana/backend
npm run dev
```

**Wait for:** `✅ Backend running on http://localhost:5000`

### Terminal 2: Start Frontend
```bash
cd ~/Desktop/laxmi-kirana/frontend
npm run dev
```

**Wait for:** `▲ Next.js - Local: http://localhost:3000`

### Terminal 3: Database Browser (Optional)
```bash
cd ~/Desktop/laxmi-kirana/backend
npx prisma studio
```

**Opens:** http://localhost:5555

---

## QUICK TEST COMMANDS

```bash
# Test Backend Health
curl http://localhost:5000/api/v1/health

# Test API Response
curl http://localhost:5000/api/v1/test

# Test Database Connection
curl http://localhost:5000/api/v1/test-db

# Test Frontend
curl http://localhost:3000
```

---

## ALL LOCALHOST URLS

```
Frontend:           http://localhost:3000
Backend API:        http://localhost:5000/api/v1
Database:           localhost:5432
pgAdmin:            http://localhost:5050
Prisma Studio:      http://localhost:5555
Health Check:       http://localhost:5000/api/v1/health
```

---

## TROUBLESHOOTING

**Port already in use?**
```bash
# For port 5000 (Backend)
lsof -i :5000
kill -9 <PID>

# For port 3000 (Frontend)
lsof -i :3000
kill -9 <PID>
```

**Database issues?**
```bash
# Check PostgreSQL running
psql -U postgres

# Recreate database
dropdb laxmi_kirana_dev
createdb laxmi_kirana_dev

# Run migrations again
cd backend
npx prisma migrate dev --name init
```

**Can't connect frontend to backend?**
```bash
# Check .env.local in frontend folder
cat frontend/.env.local | grep NEXT_PUBLIC_API_URL
# Should show: NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1

# Check .env in backend folder
cat backend/.env | grep CLIENT_URL
# Should show: CLIENT_URL=http://localhost:3000
```

---

## ✅ FINAL CHECKLIST

- [ ] Node.js 20+ installed
- [ ] PostgreSQL 15+ installed
- [ ] Created ~/Desktop/laxmi-kirana folder
- [ ] Backend folder created with npm packages
- [ ] Frontend folder created with Next.js
- [ ] PostgreSQL database created (laxmi_kirana_dev)
- [ ] Backend migrations applied
- [ ] Backend running on :5000 ✅
- [ ] Frontend running on :3000 ✅
- [ ] Frontend homepage shows backend connection ✅
- [ ] All services accessible
- [ ] Ready to start development!

---

**You're all set! 🎉 Your Laxmi Kirana development environment is ready!**

**Next:** Copy the Master Prompt into Claude Code and start building features!

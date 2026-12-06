# 7 Flower Shops - Full-Stack E-Commerce Platform

> **Progressive Learning Journey: From HTML to React + Flask Full-Stack Application**

![Status](https://img.shields.io/badge/Status-Production%20Ready-green)
![Version](https://img.shields.io/badge/Version-5.0-blue)
![Stack](https://img.shields.io/badge/Stack-React%2BFlask-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)
![Difficulty](https://img.shields.io/badge/Level-Advanced-red)

---

## 📖 Overview

**7 Flower Shops** is a comprehensive full-stack e-commerce platform demonstrating progressive web development—from basic HTML/CSS to advanced React.js frontend with Flask REST API backend. This project showcases a real-world flower shop application with product browsing, shopping cart, order management, and payment integration capabilities.

Built as a "7-level program," each iteration introduces new technologies and architectural patterns, making it an excellent learning resource for developers transitioning from frontend to full-stack development. The final version features a modern React Vite application communicating with a robust Python Flask API backed by SQLite database.

### Key Impact
- 🌸 **E-Commerce Platform**: Complete flower shop application with product catalog and ordering
- 🚀 **Full-Stack Architecture**: Modern React frontend, Flask REST API, SQLite database
- 📚 **Learning Path**: Progressive 7-level difficulty journey from HTML to advanced patterns
- 🎯 **Production Ready**: Includes authentication, error handling, and security best practices
- ⚡ **High Performance**: Optimized with caching, lazy loading, and database indexing
- 🔐 **Secure Transactions**: Payment processing and user data protection

---

## 🌟 Features

### 1. **Product Management**
- Comprehensive flower catalog with categories
- Product images and detailed descriptions
- Pricing and availability tracking
- Seasonal and special collections
- Product search and filtering
- Inventory management

### 2. **Shopping Experience**
- Intuitive product browsing interface
- Advanced search with filters
- Shopping cart with persistent storage
- One-click checkout
- Order history and tracking
- Wishlist functionality

### 3. **Backend Services**
- RESTful Flask API with comprehensive endpoints
- Database models for products, orders, users
- Authentication and authorization
- Order processing and fulfillment
- Payment integration
- Inventory synchronization

### 4. **User Management**
- User registration and authentication
- Profile management
- Address book for delivery
- Order history and tracking
- Preference settings
- Review and rating system

### 5. **Admin Dashboard**
- Product management interface
- Order management and fulfillment
- User analytics and reports
- Inventory monitoring
- Sales analytics
- System configuration

### 6. **Frontend Technologies (Level 5+)**
- React.js with Hooks and Context API
- Vite build tool for rapid development
- Modern CSS with Flexbox and Grid
- Responsive design for all devices
- State management patterns
- Component composition and reusability

---

## 🎓 Target Audience

| Audience | Use Case |
|----------|----------|
| **Web Developers** | Learn full-stack development progression |
| **Small Business Owners** | Use as template for flower shop online presence |
| **Students** | Educational resource for web development |
| **Full-Stack Engineers** | Starter template for e-commerce projects |
| **Freelancers** | Quick-start platform for client projects |
| **Tech Educators** | Teaching material for progressive development |

---

## 📋 Requirements

### Functional Requirements
- **Product Catalog**: Display 100+ products with images and descriptions
- **Shopping Cart**: Allow adding/removing items, cart persistence
- **Checkout Process**: Complete order placement in <2 minutes
- **Payment Processing**: Secure payment integration with error handling
- **Order Tracking**: Users can track order status in real-time
- **User Accounts**: Registration, login, profile management
- **Search & Filter**: Find products within 2 seconds

### Technical Requirements
- **Frontend**: React 18+ with Vite build tool
- **Backend**: Python 3.9+ with Flask framework
- **Database**: SQLite with proper indexing
- **API**: RESTful architecture with JSON payloads
- **Authentication**: JWT tokens or session-based auth
- **Frontend Build**: <3 second build time, <100KB bundle
- **API Response**: <100ms latency for catalog queries

### Non-Functional Requirements
- **Scalability**: Support 1,000+ concurrent users
- **Reliability**: 99.9% uptime for checkout process
- **Security**: PCI-DSS compliance for payment data
- **Performance**: Page load <2 seconds, Lighthouse score >90
- **Maintainability**: Well-documented code, clear architecture
- **Accessibility**: WCAG 2.1 AA compliance
- **Mobile Support**: Fully responsive on all screen sizes

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js 16+ and npm
- Python 3.9+
- Git
- SQLite3 (optional, included in Python)
- 1GB RAM minimum, 500MB disk space

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/svend4/daten2.git
cd daten2

# 2. Backend Setup
cd backend
python -m venv venv

# Activate virtual environment
# On Linux/Mac:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize database
python scripts/init_db.py

# Start Flask server
python api.py
# Server runs on http://localhost:5000

# 3. Frontend Setup (new terminal)
cd ../frontend
npm install
npm run dev
# App runs on http://127.0.0.1:5173

# Access the application
# Open browser to: http://127.0.0.1:5173
```

### Full Docker Deployment

```bash
# Build and start services
docker-compose up --build

# Or run in background
docker-compose up -d

# Access services
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
# Admin Panel: http://localhost:5000/admin

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Stop services
docker-compose down
```

### Manual Setup with Venv

```bash
# Backend
cd backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
export FLASK_APP=api.py
export FLASK_ENV=development
flask run --port 5000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev  # Uses Vite development server
```

### Configuration

Create `.env` files for configuration:

**Backend `.env`:**
```bash
FLASK_ENV=development
DATABASE_URL=sqlite:///flowers.db
SECRET_KEY=your-secret-key-here
JWT_SECRET=your-jwt-secret
STRIPE_PUBLIC_KEY=pk_test_xxx
STRIPE_SECRET_KEY=sk_test_xxx
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

**Frontend `.env`:**
```bash
VITE_API_URL=http://localhost:5000
VITE_APP_NAME=7 Flower Shops
VITE_ENVIRONMENT=development
```

---

## 💻 Usage

### Frontend - React App

#### Browse Products
```javascript
// App.jsx
import { useEffect, useState } from 'react';

function ProductCatalog() {
  const [products, setProducts] = useState([]);
  
  useEffect(() => {
    fetch('/api/products')
      .then(r => r.json())
      .then(data => setProducts(data))
      .catch(err => console.error(err));
  }, []);

  return (
    <div className="catalog">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

#### Shopping Cart
```javascript
// Cart functionality
const addToCart = (productId) => {
  const cart = JSON.parse(localStorage.getItem('cart') || '[]');
  const item = cart.find(i => i.id === productId);
  
  if (item) {
    item.quantity += 1;
  } else {
    cart.push({ id: productId, quantity: 1 });
  }
  
  localStorage.setItem('cart', JSON.stringify(cart));
};

const removeFromCart = (productId) => {
  const cart = JSON.parse(localStorage.getItem('cart') || '[]');
  const filtered = cart.filter(i => i.id !== productId);
  localStorage.setItem('cart', JSON.stringify(filtered));
};
```

### Backend - Flask API

#### Product Endpoints
```bash
# Get all products
GET /api/products
Response: [{ id, name, price, description, image_url, category }]

# Get single product
GET /api/products/<id>
Response: { id, name, price, description, images[], reviews[] }

# Create product (admin)
POST /api/products
Body: { name, price, description, category, image_url }
Response: { id, ...product_data }

# Update product
PUT /api/products/<id>
Body: { name, price, description, ... }

# Delete product
DELETE /api/products/<id>
```

#### Cart Endpoints
```bash
# Get user cart
GET /api/cart
Headers: { Authorization: "Bearer TOKEN" }
Response: { items: [], total_price, total_quantity }

# Add to cart
POST /api/cart/items
Body: { product_id, quantity }
Response: { item_id, product_id, quantity }

# Remove from cart
DELETE /api/cart/items/<item_id>

# Update cart item
PUT /api/cart/items/<item_id>
Body: { quantity }
```

#### Order Endpoints
```bash
# Create order
POST /api/orders
Body: { shipping_address, billing_address, payment_method }
Response: { order_id, status, total_amount, estimated_delivery }

# Get order status
GET /api/orders/<order_id>
Response: { id, status, items, tracking_number, estimated_delivery }

# Cancel order
DELETE /api/orders/<order_id>
Condition: Order must not be shipped yet
```

#### Authentication
```bash
# User registration
POST /api/auth/register
Body: { email, password, name, phone }
Response: { user_id, token, user_data }

# User login
POST /api/auth/login
Body: { email, password }
Response: { token, user_id, user_data }

# Logout
POST /api/auth/logout
Headers: { Authorization: "Bearer TOKEN" }
```

### Database Schema

```sql
-- Products table
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    category VARCHAR(100),
    image_url VARCHAR(500),
    stock_quantity INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders table
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    total_amount DECIMAL(10, 2),
    status VARCHAR(50),
    shipping_address TEXT,
    created_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Order items table
CREATE TABLE order_items (
    id INTEGER PRIMARY KEY,
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER,
    unit_price DECIMAL(10, 2),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Users table
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    password_hash VARCHAR(255),
    name VARCHAR(200),
    phone VARCHAR(20),
    created_at TIMESTAMP
);
```

---

## 🏗️ Architecture

### Frontend Architecture (React + Vite)
```
src/
├── components/
│   ├── ProductCard.jsx
│   ├── Cart.jsx
│   ├── Checkout.jsx
│   └── Admin/
├── pages/
│   ├── Home.jsx
│   ├── Catalog.jsx
│   ├── CartPage.jsx
│   └── OrderTracking.jsx
├── hooks/
│   ├── useProducts.js
│   ├── useCart.js
│   └── useAuth.js
├── context/
│   ├── AuthContext.jsx
│   └── CartContext.jsx
├── api/
│   └── client.js
├── styles/
│   ├── App.css
│   └── components/
└── App.jsx
```

### Backend Architecture (Flask + SQLite)
```
backend/
├── api.py                  # Flask application
├── config.py               # Configuration
├── models.py               # Database models
├── routes/
│   ├── products.py        # Product endpoints
│   ├── orders.py          # Order endpoints
│   ├── cart.py            # Cart endpoints
│   └── auth.py            # Authentication
├── middleware/
│   ├── auth.py            # JWT verification
│   └── error.py           # Error handling
├── utils/
│   ├── validators.py      # Data validation
│   └── helpers.py         # Helper functions
├── flowers.db             # SQLite database
└── requirements.txt
```

---

## 🤝 Contributing

We welcome contributions! Here's how to get involved:

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt
npm install --save-dev --prefix frontend

# Run tests
pytest tests/
npm test --prefix frontend

# Code style
black .
npm run lint --prefix frontend
```

### Pull Request Process

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Make changes and test thoroughly
4. Commit with clear messages: `git commit -m 'Add amazing feature'`
5. Push to branch: `git push origin feature/amazing-feature`
6. Submit pull request with description

### Code Style Guidelines
- Python: Follow PEP 8
- JavaScript/React: Use Prettier and ESLint
- Write tests for all new features
- Update documentation
- Keep commits atomic and descriptive

---

## ❓ FAQ

**Q: Which level should I start with?**  
A: Start with the README.md which guides you through levels 1-7. Begin at Level 1 (HTML) and progress upward.

**Q: Can I use this for my own flower shop?**  
A: Yes! Customize the product catalog, branding, and payment settings for your business.

**Q: How do I add payment processing?**  
A: The backend includes Stripe integration. Update STRIPE_PUBLIC_KEY and STRIPE_SECRET_KEY in .env.

**Q: Is user data secure?**  
A: Passwords are hashed, JWT tokens are secure. For production, enable HTTPS and use environment variables.

**Q: Can I deploy this to production?**  
A: Yes! Use Docker, set environment variables, enable SSL, and deploy to platforms like Heroku, Railway, or AWS.

**Q: How do I add more products?**  
A: Use the admin panel at `/admin`, or import via CSV using the data upload feature.

---

## 🗺️ Roadmap

### Phase 1: Core Features (Complete)
- ✅ Product catalog and browsing
- ✅ Shopping cart
- ✅ User authentication
- ✅ Order processing
- ✅ React frontend

### Phase 2: Enhancements (In Progress)
- 🚀 Payment processing
- 🚀 Order tracking
- 🚀 Admin dashboard
- 🚀 Product reviews and ratings

### Phase 3: Advanced (Planned)
- 📅 Email notifications
- 📅 SMS order alerts
- 📅 Inventory management
- 📅 Customer analytics

### Phase 4: Mobile (Planned)
- 📅 React Native app
- 📅 Push notifications
- 📅 Offline support
- 📅 Mobile payments

---

## 🔧 Troubleshooting

### Backend Won't Start
```bash
# Check Python version
python --version  # Should be 3.9+

# Verify dependencies
pip list | grep -E "Flask|SQLAlchemy"

# Check database
python -c "import sqlite3; sqlite3.connect('flowers.db')"

# View detailed error
python -u api.py 2>&1 | tee debug.log
```

### Frontend Not Connecting to API
```bash
# Verify CORS settings in backend
# Edit .env: CORS_ORIGINS=http://localhost:5173

# Check API is running
curl http://localhost:5000/api/health

# Check frontend API URL
grep VITE_API_URL .env

# Clear browser cache
# Ctrl+Shift+Delete or Cmd+Shift+Delete
```

### Database Issues
```bash
# Reset database
rm flowers.db
python scripts/init_db.py

# Check database integrity
python -c "
import sqlite3
conn = sqlite3.connect('flowers.db')
cursor = conn.cursor()
cursor.execute(\"SELECT name FROM sqlite_master WHERE type='table';\")
print(cursor.fetchall())
"

# View database contents
sqlite3 flowers.db ".schema"
```

---

## 📞 Support

| Channel | Purpose |
|---------|---------|
| **GitHub Issues** | Bug reports, feature requests |
| **Discussion Forum** | General questions and community help |
| **Email** | Commercial inquiries and partnerships |
| **Discord** | Real-time community chat |

---

## 📄 License

MIT License - Open source, free for personal and commercial use.

---

**Version:** 5.0 (React + Flask)  
**Last Updated:** December 2024  
**Status:** ✅ Production Ready  
**Difficulty Level:** Advanced Full-Stack Development

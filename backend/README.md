# Aisha Beauty Backend API

A Node.js/Express backend API for the Aisha Beauty e-commerce platform.

## Features

- **Product Management**: CRUD operations for products
- **Order Management**: Create and manage customer orders
- **Admin Dashboard**: Statistics and analytics endpoints
- **MongoDB Integration**: Data persistence with Mongoose
- **CORS Support**: Cross-origin request handling for frontend integration
- **Error Handling**: Comprehensive error handling middleware

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or remote instance)
- npm or yarn

## Installation

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file with your configuration:
```env
MONGODB_URI=mongodb://localhost:27017/aisha_beauty
NODE_ENV=development
PORT=5000
CORS_ORIGIN=http://localhost:3000
```

## Running the Server

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on `http://localhost:5000`

## API Endpoints

### Products

- **GET** `/api/products` - Get all products
  - Query params: `category` (optional)
  
- **GET** `/api/products/:id` - Get a single product

- **POST** `/api/products` - Create a new product
  - Body: `{ name, description, price, category, stock, images }`

- **PUT** `/api/products/:id` - Update a product
  - Body: `{ name, description, price, category, stock, images }`

- **DELETE** `/api/products/:id` - Delete a product

### Orders

- **GET** `/api/orders` - Get all orders

- **GET** `/api/orders/:id` - Get a single order

- **POST** `/api/orders` - Create a new order
  - Body: `{ customer, items, paymentMethod }`

- **PATCH** `/api/orders/:id` - Update order status
  - Body: `{ status }`

- **DELETE** `/api/orders/:id` - Delete an order

### Admin

- **GET** `/api/admin/stats` - Get dashboard statistics

- **GET** `/api/admin/orders` - Get all orders (admin view)

### Health Check

- **GET** `/api/health` - Server health check

## Database Models

### Product
```javascript
{
  name: String (required),
  description: String,
  price: Number (required),
  category: String (enum: 'men', 'women', 'kids', 'accessories'),
  stock: Number,
  images: [String],
  createdAt: Date,
  updatedAt: Date
}
```

### Order
```javascript
{
  orderId: String (auto-generated),
  customer: {
    name: String,
    email: String,
    phone: String,
    address: String
  },
  items: [{
    product: ObjectId,
    name: String,
    price: Number,
    quantity: Number
  }],
  totalAmount: Number,
  status: String (enum: 'pending', 'processing', 'shipped', 'delivered', 'cancelled'),
  paymentMethod: String,
  orderDate: Date,
  createdAt: Date,
  updatedAt: Date
}
```

## File Structure

```
backend/
├── config/
│   └── database.js          # MongoDB connection
├── models/
│   ├── Product.js           # Product schema and model
│   └── Order.js             # Order schema and model
├── routes/
│   ├── products.js          # Product routes
│   ├── orders.js            # Order routes
│   └── admin.js             # Admin routes
├── middleware/
│   └── errorHandler.js      # Error handling middleware
├── server.js                # Main server file
├── .env                     # Environment variables
└── package.json             # Dependencies
```

## Environment Variables

- `MONGODB_URI`: MongoDB connection string
- `NODE_ENV`: Environment mode (development/production)
- `PORT`: Server port (default: 5000)
- `CORS_ORIGIN`: Frontend URL for CORS

## Error Handling

The API includes comprehensive error handling:
- Validation errors (400)
- Not found errors (404)
- Server errors (500)
- Custom error messages

## CORS Configuration

By default, CORS is configured to allow requests from `http://localhost:3000`. Update the `CORS_ORIGIN` in `.env` to match your frontend URL.

## Testing with MongoDB

To test the API, you need MongoDB running. If using a local instance:

```bash
# Start MongoDB
mongod

# Or use Docker
docker run -d -p 27017:27017 --name mongodb mongo
```

## Frontend Integration

The frontend is configured to connect to `http://localhost:5000` for API requests. Ensure the backend is running before starting the frontend.

### Frontend API Calls

1. **Products Page** fetches from `GET /api/products`
2. **Admin Dashboard** uses:
   - `GET /api/products` - Product list
   - `POST /api/products` - Add product
   - `DELETE /api/products/:id` - Delete product
   - `GET /api/admin/orders` - Order list
   - `GET /api/admin/stats` - Dashboard statistics
   - `PATCH /api/orders/:id` - Update order status

## License

ISC

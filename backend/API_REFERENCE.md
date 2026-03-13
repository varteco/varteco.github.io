# Aisha Beauty API Reference

## Base URL
```
http://localhost:5000/api
```

## Authentication
Currently no authentication required. In production, add JWT tokens.

---

## Products Endpoints

### List All Products
```
GET /products
```

**Query Parameters:**
- `category` (optional): Filter by category (men, women, kids, accessories)

**Response:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Premium Jacket",
    "description": "High-quality leather jacket",
    "price": 129.99,
    "category": "men",
    "stock": 45,
    "images": ["/images/1.jpg"],
    "createdAt": "2024-03-10T00:00:00Z",
    "updatedAt": "2024-03-10T00:00:00Z"
  }
]
```

### Get Single Product
```
GET /products/:id
```

**Response:** Single product object

### Create Product
```
POST /products
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "New Product",
  "description": "Product description",
  "price": 99.99,
  "category": "men",
  "stock": 50,
  "images": ["/images/product.jpg"]
}
```

**Response:** Created product object with _id

**Required Fields:** name, price, category

### Update Product
```
PUT /products/:id
Content-Type: application/json
```

**Request Body:** Same as POST (all fields optional)

**Response:** Updated product object

### Delete Product
```
DELETE /products/:id
```

**Response:**
```json
{
  "message": "Product deleted successfully"
}
```

---

## Orders Endpoints

### List All Orders
```
GET /orders
```

**Response:** Array of order objects with populated product details

### Get Single Order
```
GET /orders/:id
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "orderId": "ORD000001",
  "customer": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "555-0001",
    "address": "123 Main St, City, State"
  },
  "items": [
    {
      "product": "507f1f77bcf86cd799439011",
      "name": "Product Name",
      "price": 99.99,
      "quantity": 2
    }
  ],
  "totalAmount": 199.98,
  "status": "pending",
  "paymentMethod": "credit_card",
  "orderDate": "2024-03-10T00:00:00Z"
}
```

### Create Order
```
POST /orders
Content-Type: application/json
```

**Request Body:**
```json
{
  "customer": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "555-0001",
    "address": "123 Main St, City, State"
  },
  "items": [
    {
      "productId": "507f1f77bcf86cd799439011",
      "quantity": 2
    }
  ],
  "paymentMethod": "credit_card"
}
```

**Response:** Created order object with orderId

**Required Fields:** customer, items

### Update Order Status
```
PATCH /orders/:id
Content-Type: application/json
```

**Request Body:**
```json
{
  "status": "processing"
}
```

**Valid Status Values:**
- pending
- processing
- shipped
- delivered
- cancelled

**Response:** Updated order object

### Delete Order
```
DELETE /orders/:id
```

**Response:**
```json
{
  "message": "Order deleted successfully"
}
```

---

## Admin Endpoints

### Get Dashboard Statistics
```
GET /admin/stats
```

**Response:**
```json
{
  "totalProducts": 156,
  "totalCustomers": 1248,
  "monthlySales": 24580,
  "totalValue": 18430
}
```

### Get All Orders (Admin View)
```
GET /admin/orders
```

**Response:** Array of orders with populated product details

---

## Health Check

### Server Status
```
GET /health
```

**Response:**
```json
{
  "message": "Server is running"
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "message": "Missing required fields: name, price, category"
}
```

### 404 Not Found
```json
{
  "message": "Product not found"
}
```

### 500 Internal Server Error
```json
{
  "message": "Error fetching products",
  "error": "MongoDB connection failed"
}
```

---

## Example Usage with cURL

### Get all products
```bash
curl http://localhost:5000/api/products
```

### Get products by category
```bash
curl http://localhost:5000/api/products?category=men
```

### Create a product
```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "New Jacket",
    "price": 129.99,
    "category": "men",
    "stock": 50
  }'
```

### Create an order
```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customer": {
      "name": "John Doe",
      "email": "john@example.com"
    },
    "items": [
      {
        "productId": "507f1f77bcf86cd799439011",
        "quantity": 1
      }
    ]
  }'
```

### Update order status
```bash
curl -X PATCH http://localhost:5000/api/orders/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -d '{"status": "shipped"}'
```

---

## Data Types

### Product
```typescript
{
  _id: ObjectId;
  name: string;
  description?: string;
  price: number;
  category: 'men' | 'women' | 'kids' | 'accessories';
  stock: number;
  images?: string[];
  createdAt: Date;
  updatedAt: Date;
}
```

### Order
```typescript
{
  _id: ObjectId;
  orderId: string;
  customer: {
    name: string;
    email: string;
    phone?: string;
    address?: string;
  };
  items: {
    product: ObjectId;
    name: string;
    price: number;
    quantity: number;
  }[];
  totalAmount: number;
  status: 'pending' | 'processing' | 'shipped' | 'delivered' | 'cancelled';
  paymentMethod: string;
  orderDate: Date;
  createdAt: Date;
  updatedAt: Date;
}
```

---

## CORS Configuration

The API accepts requests from `http://localhost:3000` by default.

To change this, update the `CORS_ORIGIN` in `.env`:
```
CORS_ORIGIN=http://your-frontend-url.com
```

---

## Rate Limiting

Currently no rate limiting implemented. Add in production if needed.

---

## Versioning

Current API Version: 1.0.0

All endpoints are under `/api/` prefix.

---

## Support

For issues or questions, check the main README.md or server logs.

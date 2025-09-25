# 🛒 E_CommerceNEO - Modern E-Commerce Platform

A full-stack e-commerce platform built with the MERN stack (MongoDB, Express.js, React, Node.js), providing a comprehensive online shopping experience with modern features and secure payment processing.

## ✨ Features

### 🛍️ Customer Features
- **Product Catalog**: Browse extensive product collections with advanced filtering
- **Smart Search**: Find products quickly with intelligent search functionality
- **Shopping Cart**: Add, remove, and manage items with persistent cart state
- **Secure Checkout**: Multiple payment options with secure payment processing
- **User Accounts**: Registration, login, and profile management
- **Order Tracking**: Real-time order status and delivery tracking
- **Wishlist**: Save favorite products for later purchase
- **Product Reviews**: Read and write product reviews and ratings
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices

### 👨‍💼 Admin Features
- **Product Management**: Add, edit, delete, and organize products
- **Inventory Control**: Track stock levels and manage product availability
- **Order Management**: Process orders and update delivery status
- **User Management**: Manage customer accounts and permissions
- **Analytics Dashboard**: Sales reports and business insights
- **Category Management**: Organize products into categories and subcategories
- **Coupon System**: Create and manage discount codes and promotions

### 🔒 Security & Performance
- **JWT Authentication**: Secure user authentication with JSON Web Tokens
- **Password Encryption**: Bcrypt password hashing for security
- **Input Validation**: Comprehensive form validation and sanitization
- **Rate Limiting**: API protection against abuse
- **Error Handling**: Robust error management and logging
- **Optimized Performance**: Fast loading times and efficient queries

## 🛠️ Tech Stack

### Frontend
- **React.js** - Component-based UI library
- **React Router** - Client-side routing and navigation
- **Redux/Context API** - State management
- **Axios** - HTTP client for API requests
- **CSS3/SCSS** - Modern styling and responsive design
- **React Hooks** - Modern React patterns

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database for data storage
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing and security

### Additional Services
- **Stripe/PayPal** - Payment processing integration
- **Cloudinary** - Image storage and optimization
- **Nodemailer** - Email notifications
- **Multer** - File upload handling
- **Express Validator** - Input validation
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment configuration

## 🚀 Getting Started

### Prerequisites
- Node.js (version 14 or later)
- npm or yarn package manager
- MongoDB database (local or MongoDB Atlas)
- Stripe account (for payment processing)
- Cloudinary account (for image uploads)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/HRISHIKESH-hackoff/E_CommerceNEO.git
   cd E_CommerceNEO
   ```

2. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd ../client
   npm install
   ```

4. **Environment Configuration**
   
   Create `.env` file in the `server` directory:
   ```env
   # Database
   MONGODB_URI=mongodb://localhost:27017/ecommerce_neo
   # or for MongoDB Atlas
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ecommerce_neo
   
   # JWT Configuration
   JWT_SECRET=your_super_secret_jwt_key
   JWT_EXPIRES_IN=7d
   
   # Stripe Payment
   STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
   STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
   
   # Cloudinary (Image Upload)
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   
   # Email Configuration
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   
   # Server Configuration
   NODE_ENV=development
   PORT=5000
   CLIENT_URL=http://localhost:3000
   ```
   
   Create `.env` file in the `client` directory:
   ```env
   REACT_APP_API_URL=http://localhost:5000
   REACT_APP_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
   ```

5. **Start the application**
   
   Start the server (from server directory):
   ```bash
   cd server
   npm start
   # or for development
   npm run dev
   ```
   
   Start the client (in a new terminal, from client directory):
   ```bash
   cd client
   npm start
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - Admin Panel: http://localhost:3000/admin

## 📁 Project Structure

```
E_CommerceNEO/
├── client/                 # React frontend application
│   ├── public/            # Public assets and HTML template
│   ├── src/
│   │   ├── components/    # Reusable React components
│   │   ├── pages/         # Main page components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── context/       # React context providers
│   │   ├── services/      # API service functions
│   │   ├── utils/         # Utility functions
│   │   ├── styles/        # CSS and SCSS files
│   │   └── assets/        # Images and static assets
│   └── package.json       # Frontend dependencies
│
├── server/                # Node.js backend application
│   ├── controllers/       # Route controllers
│   ├── models/           # MongoDB/Mongoose models
│   ├── routes/           # API route definitions
│   ├── middleware/       # Custom middleware functions
│   ├── utils/            # Server utility functions
│   ├── config/           # Configuration files
│   └── server.js         # Main server entry point
│
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile

### Products
- `GET /api/products` - Get all products with pagination
- `GET /api/products/:id` - Get single product details
- `GET /api/products/category/:category` - Get products by category
- `GET /api/products/search?q=query` - Search products
- `POST /api/products` - Create new product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Cart
- `GET /api/cart` - Get user's cart
- `POST /api/cart/add` - Add item to cart
- `PUT /api/cart/update` - Update cart item quantity
- `DELETE /api/cart/remove/:id` - Remove item from cart
- `DELETE /api/cart/clear` - Clear entire cart

### Orders
- `GET /api/orders` - Get user's orders
- `GET /api/orders/:id` - Get specific order details
- `POST /api/orders` - Create new order
- `PUT /api/orders/:id/status` - Update order status (Admin)

### Payment
- `POST /api/payment/create-intent` - Create Stripe payment intent
- `POST /api/payment/confirm` - Confirm payment
- `POST /api/payment/webhook` - Handle Stripe webhooks

## 🎯 Usage

### For Customers
1. **Browse Products**: Explore the product catalog with filters and search
2. **Create Account**: Register for personalized shopping experience
3. **Add to Cart**: Select products and manage shopping cart
4. **Secure Checkout**: Complete purchase with multiple payment options
5. **Track Orders**: Monitor order status and delivery updates

### For Administrators
1. **Admin Login**: Access admin panel with privileged account
2. **Manage Products**: Add, edit, or remove products from catalog
3. **Process Orders**: Review and update order statuses
4. **Monitor Sales**: View analytics and business reports
5. **Manage Users**: Handle customer accounts and support

## 🌟 Features in Development
- [ ] Mobile app development (React Native)
- [ ] Advanced recommendation system
- [ ] Multi-vendor marketplace support
- [ ] Live chat customer support
- [ ] Social media integration
- [ ] Advanced analytics and reporting
- [ ] Inventory management automation
- [ ] Multi-language support
- [ ] Subscription-based products
- [ ] Advanced SEO optimization

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow ESLint and Prettier configurations
- Write comprehensive tests for new features
- Update documentation for API changes
- Ensure responsive design compatibility
- Follow security best practices

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Hrishikesh Mandal**
- GitHub: [@HRISHIKESH-hackoff](https://github.com/HRISHIKESH-hackoff)
- Email: hrishikesh@example.com

## 🙏 Acknowledgments

- [MongoDB](https://www.mongodb.com/) for the robust database solution
- [Express.js](https://expressjs.com/) for the flexible web framework
- [React](https://reactjs.org/) for the powerful frontend library
- [Node.js](https://nodejs.org/) for the efficient runtime environment
- [Stripe](https://stripe.com/) for secure payment processing
- [Cloudinary](https://cloudinary.com/) for image management services

## 🔗 Useful Links

- [Live Demo](https://your-demo-url.com) (Coming Soon)
- [API Documentation](https://your-api-docs-url.com) (Coming Soon)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

⭐ If you found this project helpful, please give it a star on GitHub!

---

**Happy Shopping! 🛒✨**

*Built with ❤️ using the MERN Stack*

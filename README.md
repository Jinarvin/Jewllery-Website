# Gypsy's Pouch - Jewelry E-commerce Website

A modern, responsive MERN stack e-commerce website for handmade and imported jewelry, accessories, and room decor. Built with React, Node.js, Express, and MongoDB.

## 🌟 Features

### Customer Features
- **Homepage & Story**: Welcoming homepage with banner, featured products, and brand story
- **Product Browsing**: Browse products with advanced filtering and search
- **Mystery Pouch Selection**: Special themed mystery pouches with surprise items
- **Shopping Cart**: Full cart functionality with quantity management and checkout
- **Wishlist**: Save products to wishlist (works without login)
- **User Authentication**: Secure registration and login system
- **Product Reviews**: Customer reviews with star ratings
- **Search with Autocomplete**: Intelligent search with suggestions
- **Contact Form**: Customer inquiry and custom order form
- **Social Integration**: Facebook and Instagram integration with Messenger/DM

### Admin Features
- **Admin Dashboard**: Password-protected admin area
- **Product Management**: Add, update, delete products with image upload
- **Order Management**: View and manage customer orders
- **User Management**: Manage customer accounts and data
- **Contact Management**: Handle customer inquiries and messages
- **Analytics**: Sales statistics and performance metrics

### Technical Features
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Real-time Search**: Instant search with autocomplete
- **Image Optimization**: Cloudinary integration for image management
- **Security**: JWT authentication, input validation, rate limiting
- **Performance**: Optimized loading, caching, and lazy loading
- **SEO Optimized**: Meta tags, structured data, and social sharing

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Redux Toolkit** - State management
- **React Router** - Navigation
- **Tailwind CSS** - Styling
- **React Query** - Data fetching
- **Framer Motion** - Animations
- **React Hook Form** - Form handling

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **Multer** - File uploads
- **Cloudinary** - Image storage

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Nodemon** - Development server
- **Concurrently** - Run multiple commands

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd gypsys-pouch-jewelry-website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   ```bash
   cp env.example .env
   ```
   
   Update `.env` with your configuration:
   ```env
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/gypsys-pouch
   JWT_SECRET=your_jwt_secret_key_here
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_app_password
   ```

4. **Start the server**
   ```bash
   npm run server
   ```

### Frontend Setup

1. **Navigate to client directory**
   ```bash
   cd client
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

### Database Setup

1. **Local MongoDB**
   - Install MongoDB locally
   - Start MongoDB service
   - Create database: `gypsys-pouch`

2. **MongoDB Atlas (Recommended)**
   - Create MongoDB Atlas account
   - Create new cluster
   - Get connection string
   - Update `MONGODB_URI` in `.env`

### Initial Data Setup

1. **Create Admin User**
   ```bash
   # Register through the website or use MongoDB Compass
   # Set role to 'admin' in the database
   ```

2. **Add Sample Products**
   - Use the admin dashboard to add products
   - Upload product images to Cloudinary
   - Set categories and pricing

## 🚀 Usage

### Development
```bash
# Run both frontend and backend
npm run dev

# Run only backend
npm run server

# Run only frontend
npm run client
```

### Production
```bash
# Build frontend
npm run build

# Start production server
npm start
```

## 📁 Project Structure

```
gypsys-pouch-jewelry-website/
├── client/                 # React frontend
│   ├── public/            # Static files
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API services
│   │   ├── store/         # Redux store
│   │   ├── utils/         # Utility functions
│   │   └── App.js         # Main app component
│   └── package.json
├── models/                # MongoDB models
├── routes/                # API routes
├── middleware/            # Custom middleware
├── server.js              # Express server
└── package.json
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `NODE_ENV` | Environment (development/production) | Yes |
| `PORT` | Server port | Yes |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | JWT secret key | Yes |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | Yes |
| `CLOUDINARY_API_KEY` | Cloudinary API key | Yes |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | Yes |
| `EMAIL_HOST` | SMTP host | No |
| `EMAIL_PORT` | SMTP port | No |
| `EMAIL_USER` | Email username | No |
| `EMAIL_PASS` | Email password | No |

### API Endpoints

#### Authentication
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update profile

#### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `GET /api/products/featured` - Get featured products
- `GET /api/products/mystery-pouches` - Get mystery pouches
- `GET /api/products/search` - Search products

#### Orders
- `POST /api/orders` - Create order
- `GET /api/orders/myorders` - Get user orders
- `GET /api/orders/:id` - Get order details

#### Reviews
- `POST /api/reviews` - Create review
- `GET /api/reviews/product/:id` - Get product reviews

#### Wishlist
- `GET /api/wishlist` - Get user wishlist
- `POST /api/wishlist/:id` - Add to wishlist
- `DELETE /api/wishlist/:id` - Remove from wishlist

## 🎨 Customization

### Styling
- Modify `client/src/index.css` for global styles
- Update `client/tailwind.config.js` for theme customization
- Use Tailwind CSS classes for component styling

### Components
- All components are in `client/src/components/`
- Pages are in `client/src/pages/`
- Add new routes in `client/src/App.js`

### Database Models
- Models are in `models/` directory
- Update schemas as needed
- Add new models for additional features

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Input validation and sanitization
- Rate limiting
- CORS configuration
- Helmet.js security headers
- XSS protection

## 📱 Responsive Design

The website is fully responsive with:
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Touch-friendly interface
- Optimized images and loading

## 🚀 Deployment

### Heroku
1. Create Heroku app
2. Set environment variables
3. Connect MongoDB Atlas
4. Deploy with Git

### Vercel (Frontend)
1. Connect GitHub repository
2. Set build command: `npm run build`
3. Set output directory: `client/build`

### Railway
1. Connect GitHub repository
2. Set environment variables
3. Deploy automatically

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -am 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Email: support@gypsyspouch.com
- Create an issue on GitHub
- Check the documentation

## 🙏 Acknowledgments

- React team for the amazing framework
- Tailwind CSS for the utility-first CSS framework
- MongoDB for the database
- Cloudinary for image management
- All contributors and supporters

---

**Made with ❤️ for Gypsy's Pouch** 
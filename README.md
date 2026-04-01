# ElectroHub - Premium Electronics Sales Website

## Project Overview
ElectroHub is a modern, responsive e-commerce website for selling premium electronics and tech gadgets. The website is built with HTML5, CSS3, JavaScript, Bootstrap 5, and localStorage for data persistence.

## Features Implemented

### Pages
1. **Home Page** (index.html)
   - Hero section with call-to-action
   - Featured products showcase with 6 products
   - Features/benefits section
   - Newsletter subscription
   - Responsive navigation bar

2. **Contact Page** (contact.html)
   - Contact information display
   - Contact form with JavaScript validation
   - Form fields: Full Name, Email, Phone, Subject, Message
   - LocalStorage integration to save contacts
   - Success/error messages

3. **Login Page** (login.html)
   - Email and password authentication
   - JavaScript form validation
   - "Remember Me" functionality
   - Password visibility toggle
   - Session management with localStorage

4. **Register Page** (register.html)
   - User registration form with comprehensive validation
   - Fields: First Name, Last Name, Email, Phone, Address, City, Zip Code, Password
   - Password strength indicator
   - Password confirmation validation
   - Terms and conditions acceptance
   - Duplicate email prevention

5. **Profile Page** (profile.html)
   - User profile display
   - Edit profile functionality
   - User information management
   - Member statistics
   - Logout functionality

6. **Cart Page** (cart.html)
   - Shopping cart display
   - Quantity management
   - Remove items functionality
   - Order summary with calculations
   - Shipping and tax calculations
   - Checkout functionality
   - Order creation and storage

## Technology Stack

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Custom styling with modern design
- **Bootstrap 5**: Responsive grid and components
- **JavaScript**: Form validation and interactive features
- **Font Awesome 6**: Icon library

### Data Storage
- **localStorage**: User data, cart items, orders, contacts

## Key Features

### Validation
- ✅ Email validation
- ✅ Password strength checking
- ✅ Phone number validation
- ✅ Form field validation
- ✅ Password confirmation matching
- ✅ Terms acceptance checking
- ✅ Duplicate email prevention

### User Authentication
- ✅ User registration with localStorage
- ✅ Login authentication
- ✅ Session management
- ✅ Remember me functionality
- ✅ Logout functionality

### E-commerce Features
- ✅ Product display with pricing
- ✅ Add to cart
- ✅ Cart quantity management
- ✅ Remove items from cart
- ✅ Order summary calculation
- ✅ Shipping cost calculation
- ✅ Tax calculation
- ✅ Order placement
- ✅ Responsive cart display

### Design Features
- ✅ Modern gradient color scheme
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Smooth animations and transitions
- ✅ Consistent navigation bar across all pages
- ✅ Professional typography
- ✅ Intuitive user interface
- ✅ Cart badge updates
- ✅ Dynamic content updates

## File Structure

```
ASM FINAL/
├── index.html          # Home page
├── contact.html        # Contact page
├── login.html          # Login page
├── register.html       # Register page
├── profile.html        # User profile page
├── cart.html           # Shopping cart page
└── README.md           # This file
```

## localStorage Schema

### Users
```javascript
[
  {
    firstName: string,
    lastName: string,
    email: string,
    phone: string,
    address: string,
    city: string,
    zipcode: string,
    password: string
  }
]
```

### Current User
```javascript
{
  email: string,
  firstName: string,
  lastName: string
}
```

### Cart
```javascript
[
  {
    name: string,
    price: number,
    quantity: number
  }
]
```

### Orders
```javascript
[
  {
    orderID: string,
    date: string,
    items: array,
    subtotal: number,
    shipping: number,
    tax: number,
    total: number,
    status: string
  }
]
```

### Contacts
```javascript
[
  {
    firstName: string,
    lastName: string,
    email: string,
    phone: string,
    subject: string,
    message: string,
    timestamp: string
  }
]
```

## How to Use

### Running Locally
1. Extract all files to a directory
2. Open any HTML file with a web browser
3. Navigate using the navigation bar

### Testing the Website

#### Register a New Account
1. Click "Register" in the navbar
2. Fill in all required fields
3. Accept terms and conditions
4. Click "Create Account"

#### Login
1. Click "Login" in the navbar
2. Enter your email and password
3. Check "Remember me" if desired
4. Click "Login"

#### Browse Products
1. On the Home page, view featured products
2. Click "Add to Cart" to add items
3. Cart badge updates automatically

#### Add to Cart
1. Click "Add to Cart" button on any product
2. Confirm via alert
3. Cart count increases

#### View Cart
1. Click "Cart" in the navbar
2. Manage quantities using +/- buttons
3. Review order summary
4. Click "Proceed to Checkout"

#### Manage Profile
1. Click "Profile" in the navbar (only visible when logged in)
2. View your information
3. Click "Edit Profile" to modify data
4. Click "Save Changes"

#### Contact Support
1. Click "Contact" in the navbar
2. Fill in the contact form
3. Submit to save message to localStorage

## Deployment to GitHub Pages

### Prerequisites
- GitHub account
- Git installed on your computer

### Steps

1. **Create a GitHub Repository**
   - Go to https://github.com/new
   - Name your repository: `electrohub` (or any name)
   - Make it Public
   - Click "Create repository"

2. **Initialize Git in Your Project**
   ```bash
   cd "path/to/ASM FINAL"
   git init
   git add .
   git commit -m "Initial commit: Deployed ElectroHub website"
   ```

3. **Add Remote and Push**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/electrohub.git
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click "Settings"
   - Scroll to "GitHub Pages" section
   - Under "Source", select "Deploy from a branch"
   - Select "main" branch and "/" (root) folder
   - Click "Save"

5. **Access Your Website**
   - Your site will be available at: `https://YOUR_USERNAME.github.io/electrohub/`
   - Wait a few minutes for the site to build and deploy

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Testing Credentials

**Test User Account:**
- Email: test@example.com
- Password: Test123

(Create this account after deployment using the Register page)

## Sample Products in Store

1. Laptop Pro 15 - $1,299
2. Wireless Headphones - $199
3. Smartphone X12 - $999
4. Tablet Ultra - $599
5. Professional Camera - $1,499
6. Gaming Console - $499

## Features Overview

| Feature | Status | Details |
|---------|--------|---------|
| Responsive Design | ✅ | Mobile, Tablet, Desktop |
| Form Validation | ✅ | All forms validated |
| LocalStorage | ✅ | Data persistence |
| Shopping Cart | ✅ | Full functionality |
| User Auth | ✅ | Login/Register/Logout |
| Navbar | ✅ | On every page |
| Bootstrap | ✅ | Used throughout |
| Beautiful Design | ✅ | Modern gradient UI |
| Over 100 lines | ✅ | Each file > 100 lines |

## Future Enhancements

- Payment gateway integration
- Email notifications
- Product search and filtering
- User ratings and reviews
- Wishlist functionality
- Order tracking
- Admin dashboard
- Product inventory management
- User profile avatar upload
- Dark mode theme

## Notes

- All code is contained in individual HTML files
- No external CSS or JS files needed (all inline or CDN)
- Bootstrap and Font Awesome loaded from CDN
- Data persists using browser localStorage
- No backend server required for testing

## Support

For support or questions, please use the Contact page in the website.

## License

This project is created for educational purposes.

---

**Created:** 2024
**Website:** ElectroHub - Premium Electronics Store

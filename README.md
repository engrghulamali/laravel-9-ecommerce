<h2>Laravel 9 Ecommerce Project</h2>
<br>
<p>This is laravel project from Coding Studio bootcamp. An E-Commerce website using Laravel version 9, this application has the following features:</p>
<ul>
  <li>Authentication Scaffolding</li>
  <li>Create Product</li>
  <li>Show All Product</li>
  <li>Show Detail Product</li>
  <li>Update Product</li>
  <li>Delete Product</li>
  <li>Add to Cart</li>
  <li>Show Cart</li>
  <li>Update Cart</li>
  <li>Delete Cart</li>
  <li>Checkout</li>
  <li>Show Order</li>
  <li>Show Specific Order</li>
  <li>Submit Payment Receipt</li>
  <li>Confirm Payment</li>
  <li>Show Profile</li>
  <li>Change Profile Details</li>
  <li>Styling UI</li>
  <li>Show Total Price in Cart and Order</li>
  <li>Admin Seeding</li>
  <li>Middleware Admin</li>
  <li>Middleware Group</li>
  <li>Roles for Order Feature</li>
</ul>

# 🚀 Laravel Project Setup

## Requirements
- PHP >= 8.1  
- Composer  
- Node.js >= 16 & npm  
- MySQL (or your preferred database)

---

## Installation

```bash
# Clone repository
git clone <repo-url>
cd project-directory

# Copy environment file
cp .env.example .env

# Update .env with database details
nano .env   # or use your editor

# Install dependencies
composer install
npm install

# Generate app key
php artisan key:generate

# Run migrations
php artisan migrate

# Build frontend assets
npm run dev   # for development
# npm run build   # for production

# Start local server
php artisan serve

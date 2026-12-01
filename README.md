# UrbanTrendzStore

UrbanTrendzStore is a Django-based e-commerce web application designed to provide a simple and convenient online shopping experience. Users can browse products, manage their shopping carts, and place orders through the platform.

## Features

- **Product Management:** Browse and view available products.
- **User Accounts:** User registration and account management.
- **Shopping Cart:** Add, remove, and manage products in the cart.
- **Order Management:** Place orders and manage customer orders.
- **Product Images:** Display product images and details.
- **Responsive Interface:** User-friendly shopping interface.

## Technology Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript, Django Templates
- **Database:** SQLite
- **Version Control:** Git & GitHub
- **Hosting:** PythonAnywhere

## Project Structure

```text
UrbanTrendzStore/
│
├── account/          # User authentication and accounts
├── cartApp/          # Shopping cart functionality
├── orderApp/         # Order management
├── productApp/       # Product management
├── djangoEcommerce/  # Main Django configuration
├── templates/        # HTML templates
├── static/           # CSS, JavaScript and static assets
├── media/            # Uploaded product images
├── manage.py
└── requirements.txt
```

## Installation & Local Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd UrbanTrendzStore
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Apply database migrations**

```bash
python manage.py migrate
```

**5. Start the development server**

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## Deployment

The application was deployed using **PythonAnywhere**, providing a publicly accessible environment for the Django application.

## License

This project is available for educational and personal learning purposes.

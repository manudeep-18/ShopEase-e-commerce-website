# 🛍️ ShopEase E-Commerce Website

ShopEase is a full-stack electronics e-commerce prototype built with HTML, CSS,
JavaScript, Flask, and MongoDB. It includes account management, catalogue
browsing, shopping cart and wishlist support, Razorpay checkout, order tracking,
and camera-assisted product discovery.

## ✨ Features

- 👤 User signup, login, logout, profile management, and password reset
- 📧 Email signup verification and password-reset OTPs
- 🔎 Electronics catalogue and product search
- 🛒 Shopping cart, wishlist, and product ratings
- 📷 Camera or image-based product discovery using browser-side OCR and image classification
- 🤖 Shopping assistant with an offline catalogue-based mode and optional Groq integration
- 💳 Cash-on-delivery and Razorpay prepaid checkout
- 🧾 Server-side price, tax, delivery, and payment verification
- 📦 Order history, order details, status updates, returns, replacements, and refunds
- 📱 Responsive storefront pages

## 🧰 Tech Stack

### 🎨 Frontend

- HTML5
- CSS3
- Vanilla JavaScript
- Tesseract.js
- TensorFlow.js and MobileNet

### ⚙️ Backend

- Python 3.11
- Flask
- PyMongo
- Razorpay SDK
- Gunicorn

### 🗄️ Data and External Services

- MongoDB or MongoDB Atlas
- SMTP email providers such as Gmail
- Groq for optional AI assistant responses
- Razorpay for prepaid payments

## 📁 Project Structure

```text
ShopEase-e-commerce-website/
├── backend/
│   ├── app.py                         # Flask app and API routes
│   ├── migrate_sqlite_to_mongodb.py  # Legacy SQLite migration utility
│   ├── shopease.db                    # Legacy SQLite backup
│   └── tests/                         # Pytest API and integration tests
├── frontend/
│   ├── index.html                     # Storefront
│   ├── product.html                   # Product details
│   ├── cart.html                      # Shopping cart
│   ├── payment.html                   # Checkout
│   ├── orders.html                    # Order history
│   ├── order-details.html             # Order details
│   ├── login.html
│   ├── signup.html
│   ├── profile.html
│   ├── electronics.html
│   ├── style.css
│   └── *.js
├── .env.example
├── requirements.txt
├── run_app.ps1
├── Procfile
├── railway.json
└── runtime.txt
```

## 📋 Requirements

- Windows with PowerShell
- Python 3.11
- MongoDB Community Server or MongoDB Atlas
- SMTP account for verification and password-reset emails
- Razorpay test account for prepaid-payment testing

Python packages are listed in [requirements.txt](requirements.txt).

## 🚀 Local Setup

### 1️⃣ Clone and open the project

```powershell
git clone https://github.com/manudeep-18/ShopEase-e-commerce-website.git
cd ShopEase-e-commerce-website
```

### 2️⃣ Create a virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks script activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 3️⃣ Configure environment variables

Create a local `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Replace placeholder values with your own credentials. The application loads
`.env` with `python-dotenv`; variables already set in the PowerShell process
take precedence.

| Variable | Purpose |
|---|---|
| `FLASK_SECRET_KEY` | Signs Flask sessions. Use a long random value. |
| `FLASK_SESSION_COOKIE_SECURE` | Set to `1` on HTTPS; keep `0` for local HTTP. |
| `MONGODB_URI` | MongoDB connection string. |
| `MONGODB_DATABASE` | Database name; defaults to `shopease`. |
| `SMTP_HOST` | SMTP server hostname. |
| `SMTP_PORT` | SMTP port, usually `587`. |
| `SMTP_USERNAME` | SMTP account username or Gmail address. |
| `SMTP_PASSWORD` | SMTP password or Google App Password. |
| `SMTP_FROM` | Sender name and address. |
| `GROQ_API_KEY` | Optional Groq API key. |
| `GROQ_MODEL` | Optional Groq model name. |
| `RAZORPAY_KEY_ID` | Razorpay test/live key ID. |
| `RAZORPAY_KEY_SECRET` | Razorpay test/live key secret. |

Never commit `.env` or expose secret values in frontend code.

### 4️⃣ Start MongoDB

For a local MongoDB installation, the default connection is:

```text
mongodb://localhost:27017
```

You can set MongoDB variables explicitly in PowerShell:

```powershell
$env:MONGODB_URI = "mongodb://localhost:27017"
$env:MONGODB_DATABASE = "shopease"
```

For MongoDB Atlas, create a database user, add your public IP to Atlas network
access, and set `MONGODB_URI` to your Atlas connection string.

### 5️⃣ Run the application

```powershell
python backend/app.py
```

Open <http://localhost:5000>.

You can also use the interactive PowerShell launcher:

```powershell
powershell -ExecutionPolicy Bypass -File .\run_app.ps1
```

The launcher reads `.env` or prompts for missing SMTP and MongoDB values.

## 🧪 Run Without MongoDB

For temporary development and testing with in-memory MongoDB data:

```powershell
$env:MONGO_MOCK_FOR_TESTS = "1"
python backend/app.py
```

Mock data is discarded when the application stops.

## 🔌 Optional Services

### 📧 Email Verification and Password Reset

Configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, and
`SMTP_FROM`. For Gmail, use a Google App Password rather than the account
password.

One-time codes expire after 10 minutes and are stored as hashes.

### 🤖 Groq Shopping Assistant

Set `GROQ_API_KEY` to enable model-generated responses. `GROQ_MODEL` is
optional and defaults to `llama-3.3-70b-versatile`.

If no Groq key is configured or Groq is unavailable, the application uses an
offline catalogue-based assistant.

### 💳 Razorpay Checkout

Set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`, preferably to test keys, and
enable automatic capture in the Razorpay dashboard.

The server:

- Recalculates totals and delivery charges
- Verifies the Razorpay payment signature
- Confirms the provider-reported amount and currency
- Requires captured payment status before creating a paid order

Card and UPI credentials remain in Razorpay Checkout and are not stored by
ShopEase.

See [PAYMENT_SETUP.md](PAYMENT_SETUP.md) for checkout details.

## 📸 Camera-Assisted Product Discovery

The browser can scan a product image in two stages:

1. Tesseract.js OCR extracts text and matches it against the catalogue.
2. TensorFlow.js with MobileNet classifies the image as a supported category
   when OCR does not produce an exact match.

Image analysis occurs in the browser. Tesseract, TensorFlow.js, MobileNet, and
product images may require internet access.

## 🧪 Testing

Run the complete pytest suite:

```powershell
python -m pytest
```

The tests use `mongomock`, stub external email and Groq behavior, and do not
make live Razorpay or email requests.

## 🔄 SQLite Migration

The repository retains `backend/shopease.db` as a legacy backup. To copy its
supported records into MongoDB:

```powershell
python backend/migrate_sqlite_to_mongodb.py
```

Use a different source file when needed:

```powershell
python backend/migrate_sqlite_to_mongodb.py --source C:\path\to\shopease.db
```

The migration is safe to rerun and does not modify the SQLite source.

## 🌐 Production Deployment

The repository includes a Gunicorn entry point for platforms such as Railway:

```text
gunicorn backend.app:app --bind 0.0.0.0:$PORT
```

Before deployment:

- Set all required environment variables on the hosting platform.
- Use HTTPS and set `FLASK_SESSION_COOKIE_SECURE=1`.
- Configure an Atlas or managed MongoDB instance.
- Use production Razorpay keys only after testing and provider configuration.
- Keep SMTP, Groq, MongoDB, and Razorpay secrets private.

## 🔗 API Overview

The Flask backend provides endpoints for:

- Authentication and account OTPs
- User profile and session state
- Cart and wishlist operations
- Product ratings
- Shopping assistant and product discovery support
- Razorpay order creation and payment verification
- Order history and order status updates

Use `/api/health` to check whether the application is running.

## 📚 Additional Documentation

- [Database setup](DATABASE_SETUP.md)
- [Payment setup](PAYMENT_SETUP.md)
- [Shopping assistant setup](ASSISTANT_SETUP.md)
- [Project context](PROJECT_CONTEXT.md)

## 🔒 Security and Limitations

ShopEase is a prototype rather than a production-certified commercial system.
Passwords are salted and hashed, OTP records are hashed and expire, and account
data is scoped to the signed-in user. The implementation should still receive
a security and privacy review before handling real customer information.

The catalogue is predefined, the image-discovery pipeline uses third-party
browser libraries and fixed mappings, and automated tests use mocked external
services. Accuracy, availability, and performance under production workloads
must be evaluated separately.

# Training Management Software

A comprehensive Training Management System built with **Laravel** and **Vue.js**.

---

## How to Set Up

Follow the steps below to set up the project on your local machine.

### **Step 1: Clone the Repository**

```bash
git clone <your-repo-url>
cd <project-folder>
```

### **Step 2: Install PHP Dependencies**

```bash
composer install
```

### **Step 3: Create Environment File**

```bash
cp .env.example .env
```

Then update your **database credentials** inside the `.env` file.

### **Step 4: Generate Application Key**

```bash
php artisan key:generate
```

### **Step 5: Run Migrations & Seeders**

```bash
php artisan migrate --seed
```

### **Step 6: Install Node Dependencies**

```bash
npm install
```

### **Step 7: Build Frontend Assets**

```bash
npm run dev
```

### **Step 8: Start the Development Server**

```bash
php artisan serve
```

---

## You're Ready

Visit **http://127.0.0.1:8000**

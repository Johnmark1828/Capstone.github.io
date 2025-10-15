# Canossa Health & Social Center Foundation Inc.
## Integrated Inventory and Outpatient System

A comprehensive web-based management system for healthcare facilities featuring patient management, inventory tracking, X-ray records, dental records, and role-based user access control.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Features](#features)
3. [Technology Stack](#technology-stack)
4. [Prerequisites](#prerequisites)
5. [Installation Guide](#installation-guide)
6. [Configuration](#configuration)
7. [Database Setup](#database-setup)
8. [Running the Application](#running-the-application)
9. [Creating Admin User](#creating-admin-user)
10. [User Roles & Permissions](#user-roles--permissions)
11. [System Modules](#system-modules)
12. [Troubleshooting](#troubleshooting)
13. [Production Deployment](#production-deployment)

---

## System Overview

The Canossa Integrated System is a modern web application designed to streamline healthcare facility operations. It provides:

- Digital patient registration and records management
- Family card grouping system for household tracking
- Complete inventory management with low stock alerts
- X-ray examination records with image uploads
- Dental treatment records with image uploads
- Role-based access control (Admin, Doctor, Dentist, Staff)
- Real-time dashboard with analytics

**Organization:** Canossa Health & Social Center Foundation Inc.
**Motto:** Justice and caring balanced

---

## Features

### Patient Management
- Complete patient registration form
- Auto-generated patient numbers
- Age calculation from date of birth
- Family card assignment
- Emergency contact information
- Search and filter capabilities
- Patient details view with full history

### Family Cards
- Group patients by household
- Track family relationships
- Shared address and contact information
- Member count tracking

### Inventory Management
- Categorized inventory items
- Stock level tracking
- Minimum stock alerts
- Unit price management
- Expiry date tracking
- Transaction history
- Low stock notifications

### X-Ray Records
- Patient X-ray examination tracking
- Body part specification
- Findings documentation
- Image upload capability
- Doctor assignment

### Dental Records
- Dental treatment tracking
- Tooth number specification
- Treatment type categorization
- Diagnosis and treatment notes
- Image upload capability
- Dentist assignment

### User Management
- Role-based access control
- User status management (Active/Inactive)
- Email-based authentication
- Profile management

### Dashboard
- Total patients count
- Inventory statistics
- X-ray and dental records count
- Low stock alerts
- Recent registrations tracking

---

## Technology Stack

### Frontend
- **React 18.3.1** - UI library
- **TypeScript 5.5.3** - Type-safe JavaScript
- **Vite 5.4.2** - Build tool and dev server
- **Tailwind CSS 3.4.1** - Utility-first CSS framework
- **Lucide React 0.344.0** - Icon library

### Backend & Database
- **Supabase** - PostgreSQL database and authentication
- **@supabase/supabase-js 2.57.4** - Supabase client library

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

---

## Prerequisites

Before you begin, ensure you have the following installed:

1. **Node.js** (version 18 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js)
   - Verify installation: `npm --version`

3. **Git** (optional, for version control)
   - Download from: https://git-scm.com/

4. **A Supabase Account**
   - Sign up at: https://supabase.com/
   - Free tier is sufficient for testing

---

## Installation Guide

### Step 1: Extract/Clone the Project

If you have a ZIP file:
```bash
# Extract the ZIP file to your desired location
# Navigate to the project folder
cd project
```

If you have a Git repository:
```bash
git clone <repository-url>
cd project
```

### Step 2: Install Dependencies

Open a terminal in the project folder and run:

```bash
npm install
```

This will install all required packages. It may take a few minutes.

---

## Configuration

### Step 1: Set Up Supabase Project

1. Go to https://supabase.com/ and sign in
2. Click "New Project"
3. Fill in the project details:
   - **Name:** Canossa Health System (or your preferred name)
   - **Database Password:** Create a strong password (save it securely)
   - **Region:** Choose the closest region to your location
4. Click "Create new project" and wait for setup to complete (1-2 minutes)

### Step 2: Get Supabase Credentials

1. In your Supabase project dashboard, click on the "Settings" icon (gear icon)
2. Go to "API" section
3. Copy the following values:
   - **Project URL** (looks like: https://xxxxxxxxxxxxx.supabase.co)
   - **anon public** key (under "Project API keys")

### Step 3: Configure Environment Variables

1. In your project folder, locate the `.env` file
2. Open it with a text editor
3. Replace the placeholder values with your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

**Important:** Never share your `.env` file or commit it to version control.

---

## Database Setup

The database schema has already been created automatically during the build process. It includes:

### Tables Created:
- `profiles` - User accounts and roles
- `family_cards` - Family grouping records
- `patients` - Patient information
- `consultations` - Doctor consultations
- `inventory_categories` - Inventory categories
- `inventory_items` - Inventory stock items
- `inventory_transactions` - Stock movement history
- `xray_records` - X-ray examination records
- `dental_records` - Dental treatment records

### Default Categories:
The system includes pre-populated inventory categories:
- Medicines
- Medical Supplies
- Dental Supplies
- Laboratory
- Office Supplies

### Security:
Row Level Security (RLS) is enabled on all tables with role-based policies.

---

## Running the Application

### Development Mode

To run the application in development mode:

```bash
npm run dev
```

The application will start at: **http://localhost:5173**

You should see output like:
```
VITE v5.4.2  ready in 500 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

Open your browser and navigate to the URL shown.

### Production Build

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

---

## Creating Admin User

Since this is the first time running the system, you need to create an admin user manually:

### Method 1: Using Supabase Dashboard

1. Go to your Supabase project dashboard
2. Click on "Authentication" in the left sidebar
3. Click "Add User" button
4. Fill in:
   - **Email:** admin@canossa.org (or your preferred email)
   - **Password:** Create a secure password
5. Click "Create User"
6. Now go to "Table Editor" in the left sidebar
7. Select the `profiles` table
8. Click "Insert" → "Insert row"
9. Fill in:
   - **id:** Copy the user ID from the authentication user you just created
   - **email:** Same email as above
   - **full_name:** Administrator
   - **role:** admin
   - **is_active:** true
10. Click "Save"

### Method 2: Using SQL Editor

1. Go to your Supabase project dashboard
2. Click on "SQL Editor" in the left sidebar
3. Click "New Query"
4. Run this SQL (replace the email and password):

```sql
-- First, create the auth user (this will generate a user ID)
-- Go to Authentication > Users in Supabase dashboard to do this step manually

-- Then, insert the profile (replace 'USER_ID_HERE' with the actual user ID from above)
INSERT INTO profiles (id, email, full_name, role, is_active)
VALUES (
  'USER_ID_HERE',
  'admin@canossa.org',
  'System Administrator',
  'admin',
  true
);
```

### Login Credentials

After creating the admin user, you can login with:
- **Email:** The email you configured
- **Password:** The password you set

---

## User Roles & Permissions

### Admin
- Full access to all modules
- Can manage users
- Can manage all records
- Can view all data

### Doctor
- Access to patient management
- Can create/view consultations
- Can manage X-ray records
- Cannot access inventory or user management

### Dentist
- Access to patient management
- Can manage dental records
- Cannot access X-ray or inventory

### Staff
- Access to patient management
- Can manage family cards
- Can manage inventory
- Cannot access X-ray, dental, or user management

---

## System Modules

### 1. Dashboard
- Real-time statistics
- Low stock alerts
- Recent activity summary
- Quick overview of all modules

### 2. Patient Management
- Register new patients
- View patient list
- Search patients
- Edit patient information
- View complete patient details
- Assign to family cards

### 3. Family Cards
- Create family cards
- View all family groups
- Track family members
- Shared contact information

### 4. Inventory Management
- Add inventory items
- Track stock levels
- View low stock alerts
- Categorize items
- Record transactions
- Track expiry dates

### 5. X-Ray Records
- Create X-ray records
- Upload X-ray images
- Record findings
- Search records by patient

### 6. Dental Records
- Create dental treatment records
- Upload dental images
- Record treatment details
- Track tooth-specific treatments

### 7. User Management (Admin Only)
- Add new users
- Assign roles
- Activate/deactivate users
- View user activity

---

## Troubleshooting

### Common Issues

#### 1. "Cannot connect to Supabase"
**Solution:**
- Check your internet connection
- Verify `.env` file has correct Supabase URL and key
- Ensure no extra spaces in `.env` file
- Restart the development server

#### 2. "Authentication error"
**Solution:**
- Verify user exists in Supabase Authentication
- Check that profile exists in profiles table
- Ensure user role is set correctly
- Try resetting password in Supabase dashboard

#### 3. "Page not loading / White screen"
**Solution:**
- Open browser console (F12)
- Check for error messages
- Verify all dependencies are installed: `npm install`
- Clear browser cache
- Try a different browser

#### 4. "Database error / RLS policy"
**Solution:**
- Verify RLS policies are created
- Check user has correct role in profiles table
- Ensure user is authenticated
- Review Supabase logs in dashboard

#### 5. "Module not found" errors
**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### 6. Port 5173 already in use
**Solution:**
```bash
# Kill the process using the port (Windows)
netstat -ano | findstr :5173
taskkill /PID <PID_NUMBER> /F

# Kill the process using the port (Mac/Linux)
lsof -ti:5173 | xargs kill -9
```

### Getting Help

If you encounter issues not covered here:

1. Check browser console for error messages
2. Check Supabase logs in dashboard
3. Verify all environment variables are set
4. Ensure database migrations ran successfully
5. Contact your system administrator

---

## Production Deployment

### Option 1: Deploy to Vercel (Recommended)

1. Create account at https://vercel.com/
2. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```
3. Deploy:
   ```bash
   vercel
   ```
4. Add environment variables in Vercel dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

### Option 2: Deploy to Netlify

1. Create account at https://netlify.com/
2. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```
3. Build the project:
   ```bash
   npm run build
   ```
4. Deploy:
   ```bash
   netlify deploy --prod
   ```
5. Add environment variables in Netlify dashboard

### Option 3: Deploy to Your Own Server

1. Build the project:
   ```bash
   npm run build
   ```
2. Copy the `dist` folder to your web server
3. Configure your web server (Apache/Nginx) to serve the static files
4. Set up SSL certificate (recommended: Let's Encrypt)
5. Configure environment variables on server

---

## System Requirements

### Minimum Requirements
- **CPU:** Dual-core processor
- **RAM:** 4GB
- **Storage:** 500MB free space
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Internet:** Stable connection (2 Mbps minimum)

### Recommended Requirements
- **CPU:** Quad-core processor
- **RAM:** 8GB
- **Storage:** 1GB free space
- **Browser:** Latest version of Chrome, Firefox, or Edge
- **Internet:** Broadband connection (5 Mbps or higher)

---

## Security Notes

1. **Never share your `.env` file**
2. **Use strong passwords** for all accounts
3. **Keep Supabase keys confidential**
4. **Enable 2FA** on your Supabase account
5. **Regular backups** through Supabase dashboard
6. **Keep Node.js and dependencies updated**
7. **Use HTTPS** in production (never HTTP)

---

## Support & Maintenance

### Regular Maintenance Tasks

1. **Weekly:**
   - Check low stock alerts
   - Review system logs in Supabase
   - Backup database

2. **Monthly:**
   - Update dependencies: `npm update`
   - Review user accounts
   - Clean up old records if needed

3. **Quarterly:**
   - Review and update security policies
   - Check for major version updates
   - Audit user access and permissions

### Backup Procedure

1. Go to Supabase Dashboard
2. Navigate to Database → Backups
3. Click "Create Backup"
4. Download backup file
5. Store securely in multiple locations

---

## Additional Information

### Project Structure
```
project/
├── src/
│   ├── components/       # Reusable UI components
│   ├── contexts/         # React context providers
│   ├── lib/             # Utility functions and configs
│   ├── pages/           # Main application pages
│   ├── App.tsx          # Main app component
│   └── main.tsx         # Application entry point
├── public/              # Static assets
├── .env                 # Environment variables
├── package.json         # Dependencies and scripts
└── README.md           # This file
```

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run code linting
- `npm run typecheck` - Check TypeScript types

### Browser Support

- Chrome/Edge: Last 2 versions
- Firefox: Last 2 versions
- Safari: Last 2 versions
- Mobile browsers: iOS Safari 12+, Chrome Android

---

## License & Credits

**Developed for:** Canossa Health & Social Center Foundation Inc.
**System:** Integrated Inventory and Outpatient System
**Version:** 1.0.0
**Year:** 2025

---

## Contact Information

For technical support or questions about the system, please contact your system administrator.

**Remember:** Justice and caring balanced

---

## Quick Start Checklist

- [ ] Node.js installed
- [ ] Project dependencies installed (`npm install`)
- [ ] Supabase project created
- [ ] Environment variables configured in `.env`
- [ ] Database setup verified
- [ ] Admin user created
- [ ] Development server running (`npm run dev`)
- [ ] Successfully logged in
- [ ] All modules accessible

---

**End of Documentation**

# Overview

LicenseHub is an enterprise software license management system designed to track, monitor, and manage software licenses efficiently. It offers features like automated expiry notifications, multi-currency cost tracking, client management, and detailed reporting. The system aims to centralize software procurement, renewal cycles, and compliance tracking to streamline operations and enhance regulatory adherence, ultimately improving regulatory adherence and operational efficiency.

# Recent Changes

## November 20, 2025
- **Replit Environment Setup & Database Migration**:
  - **PostgreSQL Integration**: Successfully migrated project to Replit environment with PostgreSQL database
  - **Database Schema Setup**: Executed `postgres_setup.sql` to create all tables with proper schema
  - **Permissions Column Added**: Added missing `permissions JSONB` column to users table for granular permission management
  - **Auto-detection Configuration**: Backend already configured with auto-detection for PostgreSQL vs MySQL (checks PGHOST environment variable)
  - **Default User Accounts**: Created admin and accounts users with default password "password"
  - **Environment Variables**: Configured PGHOST, PGPORT, PGUSER, PGPASSWORD, PGDATABASE for database connection
  - **All APIs Working**: Verified all endpoints (licenses, sales, company-settings, users, currencies) return proper JSON responses
  - **Localhost Setup Guide**: Created comprehensive `LOCALHOST_SETUP.md` for users running project on their local machines
  - **Troubleshooting Guide**: Created `TROUBLESHOOTING.md` with detailed solutions for common issues (especially database connection errors)
  - **.env.example**: Created template file with MySQL and PostgreSQL configuration examples for localhost
  - **Cross-platform Support**: Project now supports both Replit (PostgreSQL) and localhost (MySQL/PostgreSQL) seamlessly

## November 19, 2025
- **Email History Section Added to NotificationCenter**:
  - **New Email History Feature**: Added comprehensive email history tracking section to view all sent notification emails
  - **Collapsible Section**: Email History section with purple History icon and expandable/collapsible interface
  - **Mobile-Responsive Design**: Card layout for mobile devices, table layout for desktop screens
  - **Safe Date Formatting**: Implemented safeDateFormat helper function to handle MySQL datetime format and prevent Safari parsing errors
  - **Comprehensive Display**: Shows license name, serial number, recipient email, days before expiry, expiry date, and sent timestamp
  - **Smart Loading States**: Displays loading spinner, error messages with retry button, and empty state when no emails sent
  - **Auto-Refresh**: Email history automatically fetches on page load and refreshes after clearing today's log
  - **Robust Error Handling**: Guards against null/undefined dates with try-catch and returns '-' for invalid dates
  - **Color-Coded Status**: Days before expiry badges with red (expired), yellow (≤5 days), blue (>5 days) color coding
  - **Backend Integration**: Fetches data from api/notification_history.php endpoint with 100 record limit
  - **Date Format**: Mobile cards show "MMM dd, yyyy HH:mm" for sent date and "MMM dd, yyyy" for expiry; desktop table matches this format
  - **Cross-Browser Compatible**: MySQL datetime strings converted to ISO format (space replaced with 'T') for universal browser support

- **Print Invoice Feature Added**:
  - **New Print Functionality**: Added professional print invoice feature for both Purchase and Selling licenses
  - **PrintInvoiceModal Component**: Created comprehensive print modal with proper layout structure
  - **Company Branding**: Left top displays company logo from settings, right top shows complete company information
  - **License Details Display**: Middle section shows detailed license information (purchase or sale) with cost breakdown tables
  - **Footer Information**: Company details repeated in footer for professional invoice format
  - **Print Styling**: Implemented @media print CSS to hide non-printable elements (buttons, overlays) and optimize layout for printing
  - **Actions Integration**: Added purple Printer icon button in Actions column for both Purchase and Selling tabs
  - **Data Fetching**: Automatically fetches company settings and license data from respective APIs (/licenses/:id or /sales/:id)
  - **User Experience**: One-click print functionality with window.print() integration

- **Document Viewer Modal Fixed**:
  - **Fixed Missing Modal**: Added DocumentViewerModal component rendering in Licenses.tsx
  - **Eye Icon Working**: Eye icon (👁️) now properly opens modal showing uploaded documents/bills in Purchase tab
  - **Document Display**: Shows license information and provides view/download options for uploaded files
  - **Selling Tab Optimization**: Eye icon temporarily disabled in Selling tab as document viewing is not needed there

- **Critical Quantity Management Fix**:
  - **Fixed Quantity Corruption Bug**: Changed JavaScript `||` operator to `??` (nullish coalescing) in ManageLicenseModal.tsx to properly handle zero quantity values
  - **Problem Solved**: Previously, editing a fully-sold license (quantity = 0) would reset it to 1 because `||` treats 0 as falsy
  - **Backend Protection**: Removed `quantity` field from UPDATE query in LicenseController.php to prevent manual quantity edits
  - **Data Integrity**: Quantity is now exclusively managed through sales transactions, preventing accidental inventory duplication
  - **Example**: 1 laptop purchased → sold (quantity = 0) → editing now preserves quantity = 0 instead of resetting to 1

- **Serial Number Unique Constraint Fix**:
  - **Fixed Edit Save Error**: Resolved `SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry '' for key 'serial_no'` error
  - **Root Cause**: Database UNIQUE constraint on serial_no field doesn't allow multiple empty strings, but allows multiple NULL values
  - **Solution Implemented**: Convert empty and whitespace-only serial_no/invoice_no values to NULL before database operations
  - **Trim Logic**: Trim first, then check if empty to properly handle whitespace-only inputs (e.g., "   " → NULL)
  - **Applied To**: Both LicenseController::store() and LicenseController::update() methods
  - **Edge Cases Handled**: Empty strings, whitespace-only strings, NULL values all convert to NULL; legitimate values like "0" are preserved

- **Vendor Detail Page Fix**:
  - **Fixed "Vendor not found" Error**: Changed navigation in Vendors page to use vendor ID instead of vendor name
  - **URL Parameter Updated**: Vendor detail links now use `/vendors/{id}` instead of `/vendors/{name}`
  - **Resolved Navigation Issues**: Eliminated URL encoding problems and vendor name collision issues
  - **Improved Routing**: Vendor detail page now correctly receives UUID-based vendor identifiers
  - **Added Quantity Column**: Renamed "Users" column to "Quantity" in vendor detail purchases table for better clarity on how many products were purchased
  - **Fixed Quantity Display**: Updated VendorsController to ensure quantity never shows 0, minimum value is always 1 using `max(1, intval($l['quantity']))` logic

- **Selling License Bug Fixes**:
  - **Fixed 500 Internal Server Error**: Added missing `expiry_date` field to INSERT statement in `SalesController.php`
  - **Auto-populate Expiry Date**: Sale expiry date now automatically defaults to purchase's expiration date if not provided by frontend
  - **Auth User ID Fixed**: Updated hardcoded user ID in `Auth.php` to match actual database records (`2A4F4B55-F9BD-4FEA-8418-22D4E96E26AE`)
  - **Full MySQL Integration Verified**: Confirmed complete MySQL database integration with no JSON file storage, all data properly persisted
  - **Invoice Generation Working**: Auto-incrementing invoice numbers (CYB0001 format) successfully generated from MySQL

## November 18, 2025
- **Purchase License Table Enhanced with Clearer GST Calculation Display**:
  - **Added Subtotal Column**: New column showing Amount × Quantity calculation before GST for better transparency
  - **Restructured Purchase Details Section**: Now displays 4 columns instead of 3:
    - **Per Unit**: Shows individual item cost (cost_per_user)
    - **Subtotal**: Displays total before GST (Per Unit × Quantity)
    - **GST (18%)**: Calculated on subtotal amount for accuracy
    - **Total**: Final amount (Subtotal + GST)
  - **Improved Calculation Logic**: 
    - For new data: Uses `cost_per_user × quantity` for accurate subtotal calculation
    - For historical data: Falls back to stored `total_cost_inr` or `total_cost` to preserve existing records
    - GST always calculated as 18% of subtotal
    - Total always calculated as Subtotal + GST
  - **Example Calculation**: 5 laptops @ ₹75,431 each
    - Per Unit: ₹75,431
    - Subtotal: ₹3,77,155 (75,431 × 5)
    - GST: ₹67,887.90 (18% of ₹3,77,155)
    - Total: ₹4,45,042.90
  - **Robust Data Handling**: Fallback logic ensures no regressions for records lacking per-unit pricing data

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript.
- **Styling**: Tailwind CSS, supporting dark mode and responsive design.
- **State Management**: React Hooks.
- **Routing**: React Router DOM for SPA navigation.
- **Build Tool**: Vite.
- **Component Structure**: Modular, with reusable components.

## Backend Architecture
- **Runtime**: PHP 8.2+ (native cPanel support).
- **Architecture**: RESTful API with JSON responses.
- **Authentication**: Session-based authentication with PHP sessions.
- **Database Driver**: PDO (PHP Data Objects) for MySQL interaction.
- **Email Service**: PHP native `mail()` function with custom SimpleMailService wrapper for hybrid development/production email handling.

## Data Storage Solutions
- **Primary Database**: MySQL (cPanel hosted).
- **Key Tables**: `users`, `license_purchases`, `clients`, `currencies`, `email_notifications`, `notification_settings`, `vendors`, `tools`, `license_allocations`.

## Authentication & Authorization
- **Authentication**: Email/password with bcrypt hashing.
- **Session Management**: Basic session handling.
- **User Roles**: Supports Admin, Accounts, and User roles with CRUD permission controls.

## Notification System Architecture
- **Email Provider**: PHP native `mail()` function for universal email support, configured for high deliverability with SPF/DKIM/DMARC.
- **Trigger Points**: Configurable days before license expiry.
- **Delivery Method**: Professional HTML email templates with urgency-based color coding.
- **Recipients**: Client email addresses with automatic CC to admin.
- **Per-User Settings**: Notification preferences stored in `notification_settings` table.
- **Automated Scheduler**: Runs via cPanel cron job daily.
- **Configuration UI**: Web-based settings interface for notification configuration.
- **Duplicate Prevention**: Database-backed tracking prevents sending duplicate notifications.
- **Hybrid Email System**: Supports development mode (logs to files) and production mode (sends actual emails).

## UI/UX Decisions
- **Design Template**: Admin dashboard template.
- **Theming**: Dark mode support via Tailwind CSS.
- **Forms**: Multi-step license form, direct input fields for clients/vendors, comprehensive forms.
- **Currency Display**: Prioritizes INR display with real-time conversion for non-INR currencies; includes a dedicated currency management interface.
- **Dashboard Analytics**: Features a two-tab dashboard (Purchase and Sales Analytics) with consistent 2-column grid layouts, donut charts, and enhanced KPI sections.
- **Table Enhancements**: License tables feature smart invoice sorting, reordered columns, and new purchase cost breakdown details in the selling table.
- **Loading Indicators**: Both Purchase and Selling license tables display animated loading spinners with text during data fetching for better user experience.

## Technical Implementations
- **Cross-platform Compatibility**: `cross-env` for environment variables.
- **Automated Client/Vendor Creation**: License form automatically creates client and vendor records if new.
- **Data Validation**: Robust validation for fields (e.g., GST Number, exchange rates).
- **Dynamic API URL Detection**: Uses `window.location.origin` for dynamic API URL detection.
- **Environment Variable Handling**: PHP `load_env.php` for securely loading environment variables from `.env` files.
- **UUID Support**: Database tables (e.g., `vendors`) are configured to support UUIDs for primary keys.
- **Automatic Invoice Numbering**: Implemented an auto-incrementing invoice number system (e.g., CYB0001) shared across sales and purchases, with intelligent numeric sorting.
- **File Uploads**: Added bill/invoice upload capability (PDF, JPG, PNG, DOC, DOCX up to 10MB) to license purchase forms with validation.

# External Dependencies

## Core Services
- **cPanel MySQL Database**: Primary database storage.
- **PHP 8.2+**: Backend runtime with PDO for database interaction.
- **PHP mail()**: Native email sending (works with cPanel mail server).

## Development & Build Tools
- **Vite**: Frontend build tool and development server.
- **TypeScript**: For static type checking on frontend.
- **ESLint**: Code linting.
- **Tailwind CSS**: Utility-first CSS framework.
- **Concurrently**: For running PHP and React servers simultaneously in development.

## Frontend Libraries (React)
- **React**: v18.3.1 - UI library.
- **React Router DOM**: v6.22.2 - Client-side routing.
- **Recharts**: v2.12.2 - Data visualization.
- **Lucide React**: v0.344.0 - Icon library.
- **date-fns**: v3.3.1 - Date manipulation.
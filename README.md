# CampusCycle

**A student-to-student second-hand marketplace developed for Republic Polytechnic students.**

CampusCycle helps students buy, sell and exchange pre-owned items such as textbooks, electronics and study equipment. The platform encourages students to reuse useful items, reduce unnecessary spending and arrange exchanges within the campus community.

Originally developed as a team project for **C237 Software Application Development** at Republic Polytechnic, CampusCycle has since been independently improved with a redesigned interface, cloud-based database and persistent image storage.

## Live Demo

**[Visit CampusCycle](https://c237-software-development-ca-2-nu.vercel.app/)**

## Demo Video

Watch the CampusCycle walkthrough to see the marketplace,
admin approval and reservation process.

[Watch CampusCycle Demo](https://youtu.be/A2x_j6i34as)

The live application is intended for demonstration and testing. Please do not enter sensitive personal information.

## Key Features

### Marketplace

- Browse available second-hand products.
- Search, filter and sort product listings.
- View product details, prices, conditions and availability.
- Save items to a wishlist or add them to a shopping cart.
- Create and manage product listings.

### Reservations and Meetups

- Reserve items directly from product pages or the shopping cart.
- Allow sellers to propose meetup arrangements.
- Allow buyers to review and confirm meetups.
- Track reservations from request to completion.
- Cancel or reject reservations while keeping product availability accurate.
- View completed purchase and sales history.

### Ratings and Reports

- Leave ratings and feedback after completed transactions.
- Report products or users when necessary.
- Allow administrators to review reports and take appropriate action.

### Administration

- Review and approve or reject product listings.
- Moderate ratings and reports.
- Manage reported users and products.

## Screenshots

### Marketplace Homepage

The redesigned CampusCycle marketplace.

![Marketplace Homepage](screenshots/marketplace-homepage.png)
![Marketplace Products](screenshots/marketplace-products.png)

### Admin Approval

An administrator reviews submitted product listings.

![Admin Approval](screenshots/admin-approval.png)

### Meetup Arrangement

Buyers and sellers arrange an exchange through the reservation system.

![Meetup Arrangement](screenshots/meetup-proposal.png)

### Completed Transaction

A completed exchange appears in the transaction history.

![Completed Transaction](screenshots/transaction-completed.png)

## Technologies Used

| Area | Technologies |
|---|---|
| Frontend | HTML, CSS, Bootstrap, EJS, JavaScript |
| Backend | Node.js, Express.js |
| Database | TiDB Cloud (MySQL-compatible) |
| Image Storage | Cloudinary |
| File Uploads | Multer |
| Deployment | Vercel |
| Version Control | Git and GitHub |

The original project was developed using MySQL. The independently maintained version now uses TiDB Cloud to host its database.

## My Role and Contributions

CampusCycle was originally developed by a six-member team.

My main responsibility during the C237 project was the **reservation system**, which connects buyers and sellers throughout the exchange process.

My contributions included:

- Developing the reservation process for items selected from product pages and the shopping cart.
- Enabling sellers to propose meetup arrangements and buyers to confirm them.
- Implementing reservation cancellation, rejection and completion actions.
- Keeping item availability accurate when reservations were cancelled or rejected.
- Developing reservation details and completed purchase/sales history.
- Working with a teammate to connect completed transactions with the rating feature.
- Helping maintain consistent navigation, filters and footer elements across the website.

## Independent Improvements After C237

After completing the team project, I continued developing CampusCycle in my personal repository to improve its usability and make it suitable for long-term portfolio demonstration.

### 1. Marketplace UI Redesign

Redesigned the marketplace interface based on lecturer feedback.

Improvements included:

- Introducing a Forest & Cream colour theme.
- Improving typography, spacing and product presentation.
- Making the homepage more engaging for first-time visitors.
- Displaying the marketplace directly for logged-in users.
- Hiding seller names from unauthenticated visitors.
- Improving product image sizing and responsive layouts.

### 2. Independent Database Hosting

Migrated the application's database from the school-managed MySQL server to TiDB Cloud.

This allows me to maintain my own demonstration environment without depending on the original school database.

The existing seven-table database structure was retained.

### 3. Persistent Image Storage

Replaced temporary image storage with Cloudinary.

New product, rating and report images are now stored in the cloud instead of relying on Vercel's temporary filesystem.

### 4. Image Upload Validation

Improved image validation after identifying a file whose extension did not match its actual image format.

The application now checks supported file types and image signatures while retaining the existing upload-size limit.

### 5. Deployment and Testing

Updated the application's cloud configuration and deployed the independently maintained version to Vercel.

Verified that the marketplace and image uploads work with the new hosting services.

## Team Contributions

The original C237 project was developed collaboratively.

| Team Member | Main Responsibility |
|---|---|
| Hein Thu Nyi Nyi | Users, authentication and profiles |
| Thiha Aung | Products and administrator approval |
| Denna Joy | Wishlist and shopping cart |
| Zhen Cheng Chao | Reservations and completed purchase/sales history |
| Feng Kaiduo | Ratings |
| Ei Htet Htet Tun | Reports and resolution messages |

The independent improvements described above were carried out after the original team project.

## Running the Project Locally

### Prerequisites

- Node.js and npm
- A MySQL-compatible database
- A Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/ZhengChengchao/C237_SoftwareDevelopment_CA2.git
cd C237_SoftwareDevelopment_CA2
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Prepare the Database

Create an empty MySQL-compatible database and import the appropriate CampusCycle SQL schema.

The original `campuscycle_2.sql` file contains the project's earlier database setup and seed data.

Before using that file with TiDB Cloud, verify that the schema and seed data are compatible with the current application.

### 4. Configure Environment Variables

Copy `.env.example` to `.env`.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the environment variables required by the application:

```dotenv
DB_HOST=your_database_host
DB_PORT=4000
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=your_database_name

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

SESSION_SECRET=your_long_random_session_secret
PORT=3000
```

Use the correct database port for your provider. TiDB Cloud Starter uses port `4000` for the connection configured in this project.

Generate a secure session secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Never commit `.env`, database passwords or API secrets to GitHub.

### 5. Start the Application

```bash
npm start
```

Open:

`http://localhost:3000`

### 6. Create Test Accounts

Create separate accounts through the application's registration feature for testing the buyer and seller workflows.

Administrator access must be configured securely in a private demonstration database.

Do not use real student accounts or production credentials for testing.

## Project Structure

```text
CampusCycle/
├── app.js
├── views/
├── public/
│   └── uploads/
├── campuscycle_2.sql
├── .env.example
├── package.json
└── README.md
```

- `app.js` — Express setup, database connection, middleware and application routes.
- `views/` — EJS pages and reusable partials.
- `public/` — Styles, static assets and legacy demo images.
- `campuscycle_2.sql` — Original database setup and seed data.
- `.env.example` — Environment variable template.
- `package.json` — Project dependencies and scripts.

## Image Upload Implementation

CampusCycle uses Multer and Cloudinary to handle image uploads.

Multer's `memoryStorage()` temporarily holds the uploaded file in memory. Cloudinary's `upload_stream()` then transfers the image directly to cloud storage.

The returned HTTPS image URL is saved in the database.

Images are organised into separate Cloudinary folders:

- `campuscycle/products`
- `campuscycle/ratings`
- `campuscycle/reports`

Existing demo images stored under `public/uploads` remain supported for backward compatibility.

Supported file formats include JPEG, PNG, GIF and WebP.

The application enforces a 5 MB upload limit.

**Deployment note:** Vercel's standard request-body limit may prevent uploads approaching 4.5 MB, including form overhead. Smaller images are recommended for reliable uploads through the current Express implementation.

### Cloudinary Image Cleanup

The current implementation stores image URLs without separate Cloudinary public IDs.

Therefore, images are not automatically deleted from Cloudinary when a product, rating or report image is replaced or removed.

Automatic cleanup would require additional image ownership tracking and storage-management logic.

## Existing Database Migration Note

For older installations created before administrator rating moderation was introduced, the following field may need to be added to the `reservations` table:

```sql
ALTER TABLE reservations
ADD COLUMN rating_admin_delete_count INT NOT NULL DEFAULT 0
AFTER stock_restored;
```

Run this only if the column does not already exist.

## Project Background

CampusCycle was developed as an academic team project for C237 Software Application Development at Republic Polytechnic.

The original work demonstrates collaboration across multiple application features, while the later independent improvements reflect continued learning in interface design, cloud deployment and application maintenance.

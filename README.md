# CampusCycle

A lesson-aligned C237 CA2 marketplace built with one `app.js`, EJS, Bootstrap, Express and MySQL.

## Setup

1. Create or select an empty MySQL database.
2. Import `campuscycle_2.sql`.
3. Install dependencies:

   ```powershell
   npm install
   ```

4. Copy `.env.example` to `.env`:

   ```powershell
   Copy-Item .env.example .env
   ```

5. Open `.env` and replace the example values with your private database
   credentials:

   ```dotenv
   DB_HOST=your_database_host
   DB_USER=your_database_user
   DB_PASSWORD=your_database_password
   DB_NAME=your_database_name
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

   The `.env` file is ignored by Git. Do not commit or share it.

6. Start the application:

   ```powershell
   npm start
   ```

7. Open `http://localhost:3000`.

## Seed accounts

- Admin: `admin@myrp.edu.sg` / `Admin123`
- Student: `student@myrp.edu.sg` / `Student123`

Register a second student account to test buyer/seller transactions.

## Architecture

- `app.js`: Express setup, MySQL connection, middleware, validation and routes.
- `views/`: EJS pages and reusable partials.
- `public/`: Bootstrap theme adjustments and uploaded images.
- `campuscycle_2.sql`: exactly seven application tables plus seed data.
- `.env.example`: safe database configuration template.

## Contribution areas

- Hein Thu Nyi Nyi: users, authentication and profiles
- Thiha Aung: products and administrator approval
- Denna Joy: wishlist and cart
- Zhen Cheng Chao: reservations and completed purchase/sales history
- Feng Kaiduo: ratings
- Ei Htet Htet Tun: reports and resolution messages

Completed reservations provide purchase and sales history. Resolved reports provide user-facing updates, so separate purchase and notification tables are not required.

The private `.env`, `node_modules` and uploaded user files are excluded from Git.

## Image uploads

New product, rating and report images are uploaded from server memory to
Cloudinary. Multer's `memoryStorage()` makes the uploaded file available as a
temporary `Buffer`; Cloudinary's `upload_stream` sends that buffer directly to
Cloudinary without writing it to Vercel's temporary filesystem. The returned
`secure_url` is stored in the existing image column.

Cloudinary uses separate folders:

- `campuscycle/products`
- `campuscycle/ratings`
- `campuscycle/reports`

Existing demo filenames still load from `public/uploads`. New database values
must be valid Cloudinary HTTPS image URLs. JPEG, PNG, GIF and WebP files are
accepted, with a 5 MB application limit.

Vercel's standard Function request-body limit is 4.5 MB, including multipart
form overhead. Therefore, a file close to the application's 5 MB Multer limit
can be rejected by Vercel before it reaches Express. For dependable Vercel
uploads, keep individual images comfortably below 4.5 MB.

The application does not automatically destroy a Cloudinary asset when an
image is replaced or its database record is deleted. Only `secure_url` is
stored, so the application does not have a separate, verified `public_id` to
use for safe deletion. Automatic cleanup would require adding a public-ID
column for each image type; keeping the current schema is the smaller and safer
choice for this project.

Add the three Cloudinary variables from `.env.example` to the Vercel project's
Environment Variables settings. Never expose `CLOUDINARY_API_SECRET` in EJS or
browser JavaScript.

## Existing database update

If the database was imported before administrator rating moderation was added, run this statement once:

```sql
ALTER TABLE reservations
ADD COLUMN rating_admin_delete_count INT NOT NULL DEFAULT 0
AFTER stock_restored;
```

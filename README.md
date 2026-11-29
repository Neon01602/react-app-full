# LunaMail — Cloud-Hosted Email Platform

LunaMail is a full-stack email platform built with React, Node.js, Express, MySQL, and AWS. It supports authenticated user accounts, profile management, custom-domain email sending and receiving, and cloud-backed storage for profile images and inbound email data.

## Features

### Account & login
- Register a new account, log in, and log out.
- JWT-based authentication stored in an HTTP-only cookie.
- Passwords are hashed with bcrypt.
- Access and profile actions are scoped to the authenticated user.
- View and update your own profile (name, email, phone, bio).
- Delete your own account.

### Mail
- Send emails using Amazon SES.
- Receive inbound email through SES receipt rules.
- Process inbound email asynchronously using S3 and SQS, with a Node.js worker.
- Persist mail data in MySQL and display it in the application.

### Profile images
- Upload JPG, PNG, or WEBP profile images (maximum 5 MB).
- Images are stored in a private Amazon S3 bucket.
- The server generates short-lived signed URLs for viewing images.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Backend/API | Node.js, Express |
| Authentication | JWT cookie, bcrypt |
| Database | MySQL / Amazon RDS |
| Compute | Amazon EC2 (Ubuntu) |
| Object storage | Amazon S3 |
| Email | Amazon SES |
| Queue | Amazon SQS |
| Web server / proxy | Nginx |
| Process manager | PM2 |
| AWS permissions | IAM role attached to EC2 |

## Architecture overview

### Outbound email
1. User logs in to LunaMail.
2. The React application sends a request to the Express API.
3. The backend validates the session and handles the email request.
4. Amazon SES sends the email to the recipient's email provider.

### Inbound email (asynchronous)
1. Amazon SES receives mail for the configured domain and receipt rules store the raw message in S3.
2. The inbound workflow places a notification in SQS.
3. The Node.js worker on EC2 consumes the queue, retrieves the raw email from S3, and parses it.
4. Parsed email/message data is stored in MySQL (Amazon RDS).
5. LunaMail reads the stored messages and displays them in the user's mailbox.

### Profile-image upload
1. The authenticated user uploads an image to the API.
2. The backend validates and stores it in the private S3 bucket using AWS permissions from the EC2 IAM role.
3. The application uses a short-lived signed URL to display the image.

## AWS services

- **Amazon EC2:** hosts the application and inbound processing worker.
- **Amazon RDS for MySQL:** managed relational database for users and mail data.
- **Amazon S3:** private storage for profile images and raw inbound email.
- **Amazon SES:** email sending and inbound email receiving.
- **Amazon SQS:** queue for asynchronous inbound-email processing.
- **IAM:** grants the EC2 workload access to AWS services without embedding long-lived access keys.

## Local development

1. Install Node.js LTS and MySQL.
2. Run `backend/schema.sql` in MySQL.
3. Copy `backend/.env.example` to `backend/.env` and configure local database credentials, a random JWT secret, and the required mail/AWS settings.
4. From the project root, run:
   ```bash
   npm run install:all
   npm run dev
   ```
5. Open the Vite URL shown in the terminal (normally http://localhost:5173).
6. Create an account using the registration page, then log in with that account. **No demo login credentials are provided in this README.**

Cloud mail and S3 features require configured AWS resources and permissions. Locally, use an AWS CLI profile; on EC2, use an IAM instance role. Never commit `.env`, secrets, or AWS access keys.

## Amazon RDS (MySQL)

1. Create an RDS MySQL database in the same VPC as EC2.
2. Set RDS to **not publicly accessible**.
3. Configure the database security group to allow TCP 3306 from the EC2 security group only.
4. Set `DB_HOST` to the RDS endpoint and configure `DB_USER`, `DB_PASSWORD`, and `DB_NAME`.
5. Run `backend/schema.sql` for a new database. For an existing users table, run `backend/migrations/001_add_profile_fields.sql` once, if needed.
6. Grant the app DB user the permissions it needs on the application database.

## Amazon S3

1. Create a private S3 bucket in the selected AWS region and keep Block Public Access enabled.
2. Attach an EC2 IAM role with the required object permissions for the application's bucket/prefixes.
3. Set `AWS_REGION` and `S3_BUCKET` in `backend/.env` for profile-image storage.
4. The server uploads/deletes objects and generates short-lived signed GET URLs. Do not make the bucket public or store AWS access keys in the app.

## Deployment

The deployed setup uses an Ubuntu EC2 instance, Nginx reverse proxy, and PM2 to manage the Node.js application. Keep the Node app port (3000) private behind Nginx. Configure HTTPS and secure cookies for production. Restrict SSH access to your own IP and allow HTTP/HTTPS as needed.

## API routes

- `POST /api/register`
- `POST /api/login`
- `POST /api/logout`
- `GET /api/me` — read the authenticated user's profile
- `PUT /api/me` — update own profile
- `POST /api/me/avatar` — upload own image (multipart field: `avatar`)
- `DELETE /api/me` — delete own account
- `GET /api/health`

## Security notes & future hardening

The application uses bcrypt password hashes, HTTP-only JWT cookies, authenticated-user scoping, private S3 storage, signed image URLs, and IAM-based AWS access. Before broad public production use, consider adding/validating rate limiting, CSRF protection, email verification, password reset, security headers, structured logging, monitoring, and other operational safeguards.

---
Built as a hands-on cloud project to explore full-stack development and AWS service integration.

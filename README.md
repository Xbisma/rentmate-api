# Rentmate API

REST API for Rentmate — a property rental management system built with Node.js, Express, and MongoDB.

## Features
- JWT auth with role-based access (tenant, owner, admin)
- Property listing, search, and filtering
- Rental application workflow (apply → approve/reject → tenancy)
- Maintenance request tracking
- Payment recording
- Notifications + cron-based rent/lease alerts
- Cloudinary image uploads

## Tech Stack
Node.js · Express.js v5 · MongoDB · Mongoose · JWT · Cloudinary · Multer · node-cron

## Setup

**Prerequisites:** Node.js >= 20, MongoDB, Cloudinary account

```bash
git clone https://github.com/Xbisma/rentmate-api.git
cd rentmate-api
npm install
```

Create `.env`:
```
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
CLOUDINARY_CLOUD_NAME=xxx
CLOUDINARY_API_KEY=xxx
CLOUDINARY_API_SECRET=xxx
PORT=5000
```

```bash
npm run dev    # nodemon
npm start      # production
```

## API Endpoints

### Auth `/api/users`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/register` | No | Register |
| POST | `/login` | No | Login → JWT |
| POST | `/reset-password` | No | Reset password |

### Properties `/api/properties`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/` | No | All properties |
| GET | `/filter` | No | Filter (city, price, beds) |
| GET | `/owner` | Owner | Owner's listings |
| GET | `/:id` | No | Single property |
| POST | `/` | Owner | Create (multipart) |
| PUT | `/:id` | Owner | Update |
| DELETE | `/:id` | Owner | Delete |

### Applications `/api/applications`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/` | Tenant | Apply for property |
| GET | `/tenant` | Tenant | Own applications |
| GET | `/owner` | Owner | Received applications |
| PUT | `/:id` | Owner | Approve/reject |

### Tenancies `/api/tenancies`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/` | Tenant | Active tenancies |
| GET | `/owner` | Owner | Owner's tenancies |
| GET | `/:id` | Both | Single tenancy |

### Maintenance `/api/maintenance`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/` | Tenant | Submit request |
| GET | `/tenant` | Tenant | Own requests |
| GET | `/owner` | Owner | Requests received |
| PUT | `/:id` | Owner | Update status |

### Payments `/api/payments`
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/pay` | Tenant | Pay rent |
| GET | `/tenant` | Tenant | Payment history |
| GET | `/owner` | Owner | Revenue history |

### Dashboard `/api/dashboard`
| Method | Route | Auth |
|--------|-------|------|
| GET | `/tenant` | Tenant |
| GET | `/owner` | Owner |
| GET | `/admin` | Admin |

## Auth Header
```http
Authorization: Bearer <token>
```

Roles: `tenant`, `owner`, `admin`

## Project Structure
```text
backend/
├── config/              # Cloudinary
├── controllers/
├── middleware/          # JWT auth, Multer upload
├── models/              # Mongoose schemas
├── routes/
├── services/            # Alert logic
├── utils/               # Cron jobs
└── server.js
```

## Health Check
`GET /` → `"Backend is running..."`

## License
- MIT
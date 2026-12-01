# ChemFlow — Chemical Lab Management System (Backend API)

**ChemFlow** is a modular monolith REST API built with **NestJS**, **TypeScript**, and **PostgreSQL (TypeORM)** to streamline university and research chemical laboratory operations. It centralizes chemical inventory, lab equipment and storage tracking, group memberships, time-slot bookings, automated email notifications, and compliance audit logging under role-based access control.

---

## Key Features & Modules

* **Authentication & Role-Based Access Control (`auth`, `users`, `admin`):**
  * Stateless JWT authentication (`JwtStrategy`, `JwtAuthGuard`) and granular role authorization (`RolesGuard`, `@Roles()` decorator).
  * Separate user self-profile management (`UpdateUserSelfDto`) and administrative user controls (`UpdateUserAdminDto`).
* **Chemical Inventory & Storage Management (`chemicals`, `storage`):**
  * Full CRUD operations for chemical stocks and storage locations with paginated responses (`PaginationDto`, `ResponseDto`).
* **Equipment & Storage Linking (`equipments`):**
  * Track laboratory instruments and create equipment entries directly mapped to designated storage units (`CreateEquipmentWithStorageDto`).
* **Lab Time Slots & Bookings (`slots`, `bookings`):**
  * Configure available laboratory time slots and manage resource/session reservations (`CreateBookingDto`, `UpdateBookingDto`).
* **Research & Lab Groups (`groups`):**
  * Organize students and researchers into collaborative lab groups with dedicated membership tracking (`Group`, `Membership` entities).
* **Automated SMTP Email Alerts (`mail`):**
  * Transactional email notifications powered by `MailService` for bookings, account updates, and lab alerts.
* **System Audit Trail (`audit`):**
  * Structured audit logging (`AuditLogDto`, `CreateAuditLog` entity) to track critical operations for lab safety and accountability.

---

## System Workflow

### End-to-End Operational Flow

```mermaid
flowchart TD
    A[User Login / Auth] -->|JWT + Role Verification| B{Role-Based Access}
    B -->|Admin / Lab Staff| C[Configure Storage, Equipment & Chemicals]
    B -->|Admin / Lab Staff| D[Publish Available Lab Slots]
    B -->|Student / Researcher| E[Create or Join Lab Groups]
    C --> F[Browse Chemicals, Equipment & Slots]
    D --> F
    E --> G[Submit Lab Slot / Resource Booking]
    F --> G
    G --> H[Booking Validation & Persistence]
    H --> I[Automated SMTP Email Alert via MailService]
    H --> J[Record Action in Audit Logs]
```

### Step-by-Step Workflow
1. **Authentication & Authorization:** Users authenticate via `/auth/login` to obtain a signed JWT. Protected routes validate the token through `JwtAuthGuard` and verify role permissions through `RolesGuard`.
2. **Lab Resource & Inventory Setup:** Administrators and lab staff define physical `Storage` locations, register `Equipments` linked to storage units, and maintain the `Chemicals` catalog.
3. **Group & Schedule Preparation:** Researchers form or join `Groups` (`Membership`), while staff publish open laboratory `Slots`.
4. **Booking Execution:** Authenticated users or groups reserve available `Slots` through the `Bookings` module.
5. **Notification & Audit Logging:** State changes trigger automated email alerts via the `Mail` module, while sensitive operations are logged via the `Audit` module for traceability.

---

## Tech Stack

* **Framework & Language:** Node.js, NestJS, TypeScript
* **Database & ORM:** PostgreSQL, TypeORM
* **Security:** Passport JWT, Role-Based Access Control (RBAC)
* **Utilities:** Nodemailer / SMTP, `qrcode`, `uuid`, `dotenv`
* **Linting, Formatting & Testing:** Oxlint, Prettier, Vitest

---

## Project Structure

```text
chem-flow/
├── src/
│   ├── admin/          # Administrative operations & entities
│   ├── audit/          # Audit logging controller, service, DTOs & entities
│   ├── auth/           # JWT strategy, login DTOs, RBAC guards & decorators
│   ├── bookings/       # Lab reservation endpoints, business logic & entities
│   ├── chemicals/      # Chemical inventory CRUD, pagination & DTOs
│   ├── equipments/     # Lab equipment management & storage linking
│   ├── groups/         # Lab/research groups & membership management
│   ├── mail/           # SMTP email notification module & service
│   ├── slots/          # Time-slot scheduling & availability management
│   ├── storage/        # Lab storage unit management & pagination
│   ├── users/          # User profiles, admin updates & user entities
│   ├── app.module.ts   # Root application module
│   └── main.ts         # Application entry point
├── .env.example        # Environment variable template
├── .oxlintrc.json      # Oxlint configuration
├── .prettierrc         # Prettier formatting rules
└── nest-cli.json       # NestJS CLI configuration
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/SMNahian87/ChemFlow.git](https://github.com/SMNahian87/ChemFlow.git)
cd ChemFlow
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your database, JWT, and SMTP credentials:
```bash
cp .env.example .env
```

### 4. Run the Application
```bash
# Development mode (watch)
npm run start:dev

# Production build & run
npm run build
npm run start:prod
```

# AGENTS.md — FixMate

## 1. Project mission

Build **FixMate**, a polished, responsive, full-stack, role-based device and home-appliance repair booking platform.

FixMate connects:
- **Customers** who discover services, request repairs, track progress, and pay only after completion.
- **Technicians** who publish repair services and manage incoming jobs.
- **Admins** who moderate services, manage users, monitor bookings, and review transactions.

The product must be suitable for a portfolio/recruiter review: coherent visual design, realistic data, reliable workflows, clear authorization, accessible interactions, and no dead-end buttons.

## 2. Non-negotiable working rules

1. **Read before coding.** Inspect the repository, package manager, existing code, environment examples, and current dependency versions before changing anything.
2. **Plan first.** Summarize the architecture, implementation phases, key risks, and files to create/change. Do not start a large implementation until the plan is clear.
3. **Build incrementally.** Implement one vertical slice at a time, then run the relevant checks before moving on.
4. **Keep it beginner-to-intermediate.** Prefer straightforward, readable code and familiar patterns. Avoid needless abstractions, clever generics, microservices, or over-engineering.
5. **Preserve working code.** Do not replace existing project structure or rewrite unrelated code without a clear reason. Explain necessary structural changes.
6. **Do not fake functionality.** Every visible action must work. Never use hard-coded success responses, fake payment confirmation, or client-only authorization.
7. **Validate at boundaries.** Validate request bodies, route parameters, query parameters, file uploads, and environment variables on the server.
8. **Use real persisted data.** Dashboard statistics, tables, and public service lists must come from MongoDB, not placeholder arrays, except clearly identified static marketing content.
9. **Handle all states.** Include loading, empty, error, success, and unauthorized states.
10. **Keep secrets private.** Never expose server secrets through `NEXT_PUBLIC_*`, client bundles, logs, commits, or generated documentation.
11. **No destructive commands without permission.** Do not delete user data, drop collections, reset databases, or overwrite existing environment files.
12. **Explain decisions briefly.** When a design or technical choice matters, state why in plain language.

## 3. Required architecture

Use a simple monorepo unless the repository already has a sound structure:

- `apps/web` — Next.js App Router frontend.
- `apps/api` — Express REST API.
- `packages/shared` — optional shared TypeScript types and validation schemas only if it genuinely reduces duplication.

Use TypeScript throughout. Use the package manager already present in the repository; do not switch package managers without a reason.

### Frontend
- Next.js App Router, React, TypeScript.
- Tailwind CSS and a consistent component system (shadcn/ui is acceptable).
- Use server components for data-first pages where practical; use client components only for interaction/state.
- Use React Hook Form and Zod if already installed or if they simplify validated forms.
- Use Sonner for toast notifications.
- Use Lucide icons.
- Use responsive layouts and accessible semantic HTML.

### Backend
- Express + TypeScript.
- MongoDB Node.js driver (or the existing project’s established MongoDB integration).
- Organize routes, controllers/handlers, services, middleware, validators, and database access simply.
- Keep business rules and authorization on the server.
- Use centralized error handling and consistent JSON responses.

### Authentication and authorization
- BetterAuth is the authentication source of truth and uses the MongoDB adapter.
- Configure BetterAuth additional user fields for `role`, `phone`, `area`, and `bio`; profile `image` should use the same user record.
- Public registration may choose only `customer` or `technician`. Never accept `admin` as a public registration role.
- Create the first admin through a documented, protected seed script or manual database procedure. Never ship public admin signup.
- Express must verify the authenticated identity using a supported BetterAuth session/JWT integration. Use the BetterAuth JWT plugin or another officially supported integration only after checking the installed version’s documentation. Do not invent token APIs.
- If JWT bearer tokens are used between Next.js and Express, issue/verify them through the chosen supported BetterAuth integration. Do not create a second independent login system.
- Enforce role checks and resource ownership in Express middleware/handlers. Hiding a button in the UI is not authorization.
- Never trust role, email, user ID, price, technician identity, or payment status sent by the browser.
- Keep cookie/session settings secure in production (`httpOnly`, `secure`, appropriate `sameSite`, trusted origins, and CORS allowlist).

### MongoDB collection rule

FixMate owns **exactly four application data collections**:

1. `users` — BetterAuth user records with FixMate additional fields.
2. `services`
3. `bookings`
4. `payments`

BetterAuth may create its own required authentication collections (such as sessions, accounts, and verifications); these are authentication infrastructure, not additional FixMate business collections.

Do not create separate collections for reviews, categories, notifications, carts, invoices, or audit logs. Categories and status values are enums/constants in code. If the installed BetterAuth adapter defaults to a different user collection name, configure the model/collection mapping so the user records are in the agreed `users` collection without creating a duplicate FixMate user collection.

Create appropriate indexes:
- `users.email` unique.
- `services.technicianEmail`, `services.approvalStatus`, `services.isAvailable`, `services.createdAt`.
- `bookings.customerEmail`, `bookings.technicianEmail`, `bookings.serviceId`, `bookings.status`.
- Prevent duplicate payment records with unique `payments.bookingId` and unique `payments.stripeSessionId`.

Use `ObjectId` for MongoDB document `_id` values. Where the specified schema uses string references (`serviceId`, `bookingId`), store the related ObjectId as a string consistently.

## 4. Domain model and allowed values

Keep the supplied data design as the source of truth. Do not casually rename fields.

### users
- `_id`, `name`, `email`, `image`
- `role`: `customer | technician | admin` (default `customer`)
- `phone`, `area`, `bio`

### services
- `_id`, `title`
- `category`: `Smartphone | Laptop & PC | AC | Refrigerator | TV | Washing Machine | Electrical`
- `description`, `image`, `basePrice`, `estimatedDuration`
- `serviceMode`: `Home Visit | Shop Drop-off`
- `serviceArea`
- `technicianName`, `technicianEmail`
- `approvalStatus`: `pending | approved | rejected` (default `pending`)
- `isAvailable` (default `true`)
- `createdAt`

Rules:
- Only technicians create and manage their own services.
- New services are pending and available by default.
- Only admins approve/reject services.
- Editing an existing service resets `approvalStatus` to `pending`.
- Only approved and available services are public.
- A technician may toggle availability; unavailable services disappear from public results.

### bookings
- `_id`, `serviceId`
- Snapshot fields: `serviceTitle`, `serviceImage`, `category`, `basePrice`
- `technicianName`, `technicianEmail`
- `customerName`, `customerEmail`, `customerPhone`
- `address`, `preferredDate`, `problemDescription`
- `status`: `requested | accepted | rejected | in-progress | completed | cancelled` (default `requested`)
- `finalAmount` (default to `basePrice`)
- `paymentStatus`: `unpaid | paid` (default `unpaid`)

Rules:
- A booking snapshots service and technician details so later service edits/deletion do not break booking history.
- Only customers create bookings.
- Prevent a duplicate active booking for the same customer and service when an existing booking is `requested`, `accepted`, or `in-progress`. Enforce this on the server; a client check alone is insufficient.
- Customer may cancel only while status is `requested`.
- Only the assigned technician may move a booking through valid transitions.
- Valid transitions: `requested -> accepted | rejected`; `accepted -> in-progress`; `in-progress -> completed`.
- Technician must provide a valid positive `finalAmount` when completing a job.
- No transition from terminal states (`rejected`, `completed`, `cancelled`) except payment changing `paymentStatus` from `unpaid` to `paid`.
- A booking can be paid only when status is `completed` and paymentStatus is `unpaid`.

### payments
- `_id`, `bookingId`, `serviceTitle`
- `customerName`, `customerEmail`
- `technicianName`, `technicianEmail`
- `amount`, `currency` (`usd`)
- `transactionId` (Stripe PaymentIntent ID)
- `stripeSessionId` (unique)
- `paymentStatus` (`paid`)
- `paidAt`

Rules:
- Create payment records only after verified Stripe payment.
- One booking can have at most one payment.
- Make verification idempotent; a repeated success-page request or webhook retry must not create a second payment.

## 5. API and security rules

- Use a versioned API prefix such as `/api/v1`.
- Keep route names predictable and RESTful.
- Add authentication middleware, role middleware, validation middleware, and centralized error handling.
- Validate MongoDB IDs before querying.
- Use parameterized/structured MongoDB queries; never build unsafe query objects directly from arbitrary client input.
- Add pagination for potentially large lists (users, services, bookings, transactions).
- Whitelist allowed sort fields and filter values.
- Return useful HTTP status codes and a consistent response shape.
- Do not leak stack traces, credentials, tokens, or internal database errors to clients.
- Add basic rate limiting to authentication-sensitive and payment-session endpoints.
- Configure CORS for the known frontend origin(s), not `*` with credentials.
- Protect against mass assignment: explicitly select fields that can be created/updated.
- Do not allow users to update their own role or email through the profile endpoint.
- Admin cannot change their own role.
- Ensure technicians can access only their own services and assigned bookings; customers can access only their own bookings and payments.

## 6. Image upload

Use ImgBB for service images and profile photos:
- Browser sends the selected file to the backend (or a carefully designed upload endpoint).
- Backend validates file type and size, uses the private ImgBB API key, and returns the hosted image URL.
- Accept supported image MIME types only and set a sensible file-size limit (for example 5 MB).
- Never expose the ImgBB API key in frontend code.
- Show upload progress/loading, preview, and clear error messages.
- Do not store raw image binaries in MongoDB.

## 7. Stripe payment rules

Use **Stripe test mode only**.

- Customer can initiate checkout only for their own `completed` and `unpaid` booking.
- Backend loads the booking by ID and derives the amount from `booking.finalAmount`. Never accept an amount from the browser.
- Convert USD to cents safely (integer cents); validate that the amount is positive and within Stripe limits.
- Create a Stripe Checkout Session with booking/customer metadata and success/cancel URLs.
- Redirect to the Stripe-hosted checkout URL.
- Verify the returned session with Stripe on the server. Confirm `payment_status === "paid"`, expected booking metadata, customer identity, amount, and currency before recording payment.
- Use a MongoDB transaction where supported (MongoDB Atlas replica set) to atomically insert the payment and update the booking. Also rely on unique indexes and conditional updates for idempotency.
- If a webhook is implemented, verify the Stripe signature using the raw request body and make the webhook and success-page verification share the same idempotent payment-finalization function.
- Never mark a booking paid based only on a success URL, query parameter, or client callback.
- A cancelled checkout must not change the database.

Use the test card only in local/testing instructions: `4242 4242 4242 4242`, any future expiry, any CVC.

## 8. Required routes and role access

Implement the routes requested in the project brief:

### Public
- `/`
- `/services`
- `/services/[id]`
- `/about`
- `/sign-up`
- `/sign-in`

### Payment
- `/payment/success`
- `/payment/cancel`

### Customer
- `/dashboard/customer`
- `/dashboard/customer/bookings`
- `/dashboard/customer/payments`

### Technician
- `/dashboard/technician`
- `/dashboard/technician/add-service`
- `/dashboard/technician/my-services`
- `/dashboard/technician/requests`

### Admin
- `/dashboard/admin`
- `/dashboard/admin/users`
- `/dashboard/admin/services`
- `/dashboard/admin/bookings`
- `/dashboard/admin/transactions`

### Shared authenticated
- `/dashboard/profile`

Access rules:
- Logged-out users attempting dashboard routes go to `/sign-in`, preserving a safe local return URL when appropriate.
- Authenticated users opening another role’s dashboard are redirected to their own dashboard or shown a proper Forbidden page.
- Validate return URLs to prevent open redirects.
- Payment pages are customer-only.
- Logged-in users visiting sign-in/sign-up are redirected to their own dashboard.

## 9. Required user experience

### Public site
- Sticky responsive navbar, active route styling, mobile hamburger menu.
- Consistent FixMate wrench/tool logo and brand treatment on every page.
- Logged-out navbar: Sign In and Sign Up.
- Logged-in avatar menu: name, role badge, dashboard, update profile, sign out.
- Footer with tagline, quick links, categories, contact details, social links, and the modern X mark (not the old Twitter bird).
- Home page: hero, search/CTA to services, latest six approved/available services, four-step “How it works”, popular category cards, trust points or testimonials.
- Services page: responsive service grid, search/filter/sort, friendly empty state.
- Service detail page: complete service details and technician summary.
- Repair request form is customer-only; validate phone, address, future/today preferred date, and problem description of at least 20 characters.
- A duplicate active request must show a clear error toast.
- After successful request, show a success toast and link to My Bookings.

### Dashboards
- Shared responsive dashboard layout with collapsible sidebar, top bar, user avatar/name/role, and link back home.
- Role-specific navigation.
- Reusable statistic cards and consistent status/payment badges.
- Customer: overview stats, own bookings, cancel only requested bookings with confirmation, pay only completed/unpaid bookings, payment history.
- Technician: overview stats, add service, full CRUD for own services, availability toggle, manage assigned requests with only valid actions.
- Admin: overview stats, manage users/roles (cannot change own role), moderate services, monitor all bookings, view transactions and total revenue.
- Shared profile editor: name, phone, area, bio, profile photo; email and role read-only. Updated name/photo should refresh in navbar and dashboard without signing out.
- Use charts only where they add value and are backed by real aggregation data.

### Quality and polish
- Custom loading skeletons, 404 page, error boundary, toast notifications, empty states, and confirmation dialogs.
- Responsive mobile/tablet/desktop layouts.
- Equal-height service cards and consistent image ratios.
- Good typography, whitespace, alignment, restrained colors, clear contrast, and consistent buttons.
- Avoid generic template appearance, excessive gradients, random colors, clutter, and inconsistent spacing.
- Use realistic seed data: at least 2 technician accounts, 12+ approved services across categories, and several bookings in different states. Seed scripts must be repeatable and must not overwrite existing user passwords or data unexpectedly.

## 10. Environment variables

Create `.env.example` files with placeholder values only. Never create or commit real secrets.

Likely server variables (adjust names to the actual implementation and document them):
- `MONGODB_URI`
- `MONGODB_DB_NAME`
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`
- `JWT_SECRET` only if required by the selected supported BetterAuth JWT integration
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET` only if webhook is enabled
- `IMGBB_API_KEY`
- `FRONTEND_URL`
- `PORT`
- `NODE_ENV`

Frontend-exposed variables may contain only public URLs/configuration, such as:
- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_BETTER_AUTH_URL` only if the client SDK requires it

Do not put secret keys in `NEXT_PUBLIC_*`. Validate required environment variables at server startup and fail with a clear message if missing.

## 11. Testing and acceptance

At minimum:
- Unit tests for booking transition rules, role authorization, duplicate active booking rule, and payment finalization/idempotency.
- API integration tests for protected endpoints and ownership checks where practical.
- Run lint, typecheck, tests, and production build before calling a phase complete.
- Manually verify all three roles and the key customer-to-technician-to-payment workflow.

A feature is complete only when:
- It works with persisted MongoDB data.
- Server-side validation and authorization are present.
- Loading, empty, success, and failure states are handled.
- Mobile and desktop layouts are usable.
- TypeScript/lint/build checks pass (or any existing unrelated failure is clearly documented).

## 12. Implementation order

Work in this order and keep each phase small:

1. Repository inspection, architecture plan, route map, and data model.
2. Monorepo/app setup and environment validation.
3. MongoDB connection, indexes, shared types, and validation schemas.
4. BetterAuth setup, additional fields, protected Express identity verification, role middleware, admin seed.
5. Public layout, navbar/footer, home, services list, service details, about.
6. Technician service CRUD and ImgBB upload.
7. Customer repair request creation, duplicate prevention, customer bookings/cancellation.
8. Technician request workflow and final amount.
9. Stripe Checkout and idempotent payment verification; webhook only after the core flow works.
10. Admin moderation, user management, bookings, transactions, revenue.
11. Profile update and live session refresh.
12. Seed data, tests, responsive polish, loading/error/empty states, README, deployment notes.

Do not skip ahead to Stripe or admin charts before the core service-to-booking workflow works.

## 13. Communication format for the agent

At the beginning:
- State what you inspected.
- Give a concise implementation plan.
- Identify assumptions or conflicts in the brief before coding.

After each phase:
- List files/features completed.
- List commands run and their results.
- List remaining issues and the next small step.
- Do not claim a command passed unless it was actually run.

If requirements conflict, stop and ask one focused question or explain the safest interpretation before proceeding. If a requested integration is version-sensitive, inspect installed package documentation/types rather than guessing.


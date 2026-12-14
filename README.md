### Hi, I'm Daniel Robles

Backend-leaning fullstack developer in Costa Rica (UTC-6). I build and run the software small businesses use every day: scheduling, invoicing, catalogs and in-house financing. I write the code, deploy it to my own servers and keep it working. Open to remote roles.

## Production systems

### [Agendé](https://agende.site)
Multi-tenant SaaS for appointment booking, used by barbershops, salons, a dental clinic and a law firm.
- One PostgreSQL database shared by every business. EF Core global query filters scope each request to the tenant in the JWT, and every business gets a public booking page at its own slug.
- Plan limits (employees, monthly appointments, features) are enforced in the API. Middleware blocks expired trials with a 402.
- Each business connects its own WhatsApp number for notifications. Emails and other workflows go through n8n, and invoices and payroll PDFs are rendered with Gotenberg.

`.NET 8 · ASP.NET Core · EF Core · PostgreSQL · Next.js · React · TanStack Query · Tailwind · n8n · Cloudflare R2 · Docker`

[Case study and architecture](https://github.com/DaRobles24/agende-case-study)

### [Autos Soto](https://autossoto.site)
Public catalog and admin panel for a used car dealership that finances its own sales.
- Financing engine: monthly interest cycles tied to each client's payment day, late fees prorated by actual days, an early-payment window, and the interest rate frozen on each payment so past receipts never change. Covered by unit tests.
- Admin panel installable as a PWA, with quotes and payment receipts sent as PDFs over WhatsApp and a list of overdue accounts.
- Images resized with sharp and served from Cloudflare R2. Daily encrypted database backups to a separate R2 bucket, with retention, a missed-run alert and a written restore procedure.

`Next.js · TypeScript · Prisma · PostgreSQL · NextAuth · Cloudflare R2 · Gotenberg · Docker · nginx`

### [Trinisol](https://trinisol.site)
Sales and distribution system for a cleaning products business.
- Products with several sizes and price tiers (retail, wholesale), invoices, quotes, and delivery routes that track stock carried, sold and given away.
- Each invoice gets a public token link. The PDF is rendered by Gotenberg, and an n8n webhook (signed with a shared secret) delivers it to the customer on WhatsApp.
- Dashboard with sales, paid vs. pending amounts and profit per route.

`ASP.NET Core 8 MVC · EF Core · MySQL · n8n · Gotenberg · Docker`

## Stack

- **Backend:** C#, .NET 8, ASP.NET Core (Web API and MVC), EF Core, JWT auth, rate limiting
- **Frontend:** TypeScript, Next.js, React, TanStack Query, Zustand, React Hook Form + Zod, Tailwind CSS
- **Data:** PostgreSQL, MySQL, Prisma
- **Infrastructure:** Docker Compose on a VPS, nginx, Cloudflare R2, Gotenberg
- **Automation and messaging:** n8n, WhatsApp API, Resend
- **Testing:** xUnit, Playwright

Client code lives in private repos; happy to walk through the architecture in an interview.

## Contact

[danieltico24@gmail.com](mailto:danieltico24@gmail.com) · [agende.site](https://agende.site)
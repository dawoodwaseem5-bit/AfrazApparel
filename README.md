# Afraz Apparel — Premium Knitwear Manufacturing Website

<p align="center">
  <a href="https://www.afrazapparel.com"><img src="https://img.shields.io/badge/Live_Website-afrazapparel.com-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live website"/></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
</p>

Production website for **Afraz Apparel**, a Karachi-based knitwear manufacturer supplying global brands since 2001. The site presents the company's products, manufacturing capabilities, certifications, and company profile — with an admin dashboard for managing products and downloadable documents.

<p align="center">
  <img src="docs/preview.png" alt="Afraz Apparel website" width="900" />
</p>

## Features

- Responsive marketing site built with the Next.js App Router
- Animated hero, product showcase, brand marquee, gallery, and company timeline
- Certifications and compliance section (OEKO-TEX, GRS, BCI, C-TPAT, BSCI)
- Company, team, and articles pages
- Contact form with email notifications via Resend
- Company profile and catalog downloads
- Admin dashboard with product CRUD, image uploads, and document management
- Files stored in MongoDB GridFS; no external storage service required
- Dark/light theme and Framer Motion transitions
- SEO metadata and optimized fonts

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Database | MongoDB + GridFS |
| Email | Resend |
| Animation | Framer Motion |
| Icons | Lucide React |

## Getting Started

### Prerequisites

- Node.js 20.9+
- MongoDB (local or Atlas)
- A Resend API key (only needed for the contact form)

### Installation

```bash
git clone https://github.com/dawoodwaseem5-bit/AfrazApparel.git
cd AfrazApparel
npm install
```

Create `.env.local` in the project root:

```env
MONGODB_URI=your_mongodb_connection_string
RESEND_API_KEY=your_resend_api_key
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production build

```bash
npm run build
npm start
```

## Project Structure

```text
src/
├── app/                  # App Router pages and API routes
│   ├── api/              # products, uploads, contact, downloads
│   ├── about/            # company and team
│   ├── articles/
│   ├── certifications/
│   └── admin panel/      # content management dashboard
├── components/           # UI and admin components
├── data/                 # static content and configuration
└── lib/                  # MongoDB client and GridFS helpers
```

## Deployment

Deployed on Vercel at **[afrazapparel.com](https://www.afrazapparel.com)**.

Add `MONGODB_URI` and `RESEND_API_KEY` to the Vercel project's environment variables before deploying.

## Notes

This is a client project. The code is public for portfolio purposes — please don't reuse the brand assets or content without permission.

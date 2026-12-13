<div align="center">

# HireOrbit

### Connecting talent with opportunity through intelligent recruitment.

A full-stack recruitment platform combining AI-powered resume intelligence, job discovery, applicant management, subscription-based services, and professional networking in a unified experience.

[Explore the code](https://github.com/mitesh77777/Hire-Orbit) · [Getting started](#getting-started) · [Report an issue](https://github.com/mitesh77777/Hire-Orbit/issues)

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=flat-square&logo=google&logoColor=white)
![Stripe](https://img.shields.io/badge/Payments-Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

## Overview

Traditional job portals connect candidates with vacancies but often leave applicants guessing how well their resumes align with job requirements. Recruiters, meanwhile, need a structured way to publish opportunities, review applications, and communicate hiring decisions.

**HireOrbit brings these journeys together.** It combines a two-sided recruitment platform with generative AI-assisted resume analysis, enabling candidates to make more informed career decisions while providing recruiters with a dedicated talent management workspace.

## Platform capabilities

| Module | Capabilities |
| --- | --- |
| **Resume Intelligence** | Job-specific resume analysis, estimated ATS compatibility scoring, missing keyword identification, and personalized improvement suggestions. |
| **Candidate Workspace** | Profile and resume management, job discovery, filtering, company exploration, job applications, and application-status tracking. |
| **Recruiter Workspace** | Job publishing, applicant review, candidate profile and resume inspection, selection and rejection workflows. |
| **Membership & Payments** | Membership plans supporting candidate and recruiter workflows, integrated with Stripe payments. |
| **Professional Community** | Technology-focused social feed with posts, images, and timestamps. |
| **User Experience** | Dedicated candidate and recruiter onboarding, responsive interfaces, and light and dark themes. |

## AI-powered resume intelligence

Rather than providing generic resume advice, HireOrbit evaluates a candidate's resume in the context of a specific job description. The analyzer extracts text from PDF resumes and uses Google's Gemini generative AI to produce contextual feedback.

```mermaid
flowchart LR
    A[Upload PDF resume] --> B[Extract resume text]
    C[Enter job description] --> D[Gemini AI analysis]
    B --> D
    D --> E[Estimated ATS score]
    D --> F[Missing keywords]
    D --> G[Resume improvement suggestions]
```

The analysis helps candidates recognize potential keyword gaps and communicate their relevant experience more effectively.

> AI-generated ATS scores are indicative estimates, not results from an employer's actual applicant tracking system. Recommendations should be reviewed critically and do not guarantee hiring outcomes.

## Recruitment workflows

```mermaid
flowchart TD
    A[User onboarding] --> B[Candidate]
    A --> C[Recruiter]
    B --> D[Create profile and upload resume]
    D --> E[Discover jobs]
    E --> F[Apply to a role]
    C --> G[Publish job openings]
    G --> H[Review applicants]
    F --> H
    H --> I[Select or reject]
    I --> J[Candidate tracks application status]
```

### For candidates

- Discover opportunities through job listings, filters, and company profiles.
- Maintain a professional profile and resume.
- Analyze resumes against specific job descriptions with AI-generated feedback.
- Apply to jobs and track selection or rejection decisions.
- Explore membership plans and participate in the professional community.

### For recruiters

- Create and manage recruiter profiles.
- Publish openings for multiple roles through membership plans.
- Review application counts and candidate details for each role.
- Inspect resumes and manage selection or rejection decisions.

## System overview

```mermaid
flowchart TD
    C[Candidate] --> APP[Next.js application]
    R[Recruiter] --> APP
    APP --> AUTH[Clerk authentication]
    APP --> DB[MongoDB and Mongoose]
    APP --> PAY[Stripe payments]
    APP --> AI[Google Gemini]
    APP --> ANALYTICS[Vercel Analytics]
```

This diagram represents the major application integrations, not a detailed deployment or security architecture.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application | Next.js 14, React 18, JavaScript |
| User interface | Tailwind CSS, Radix UI, Framer Motion, Lucide |
| Persistence | MongoDB, Mongoose |
| Authentication | Clerk |
| Artificial intelligence | Google Generative AI SDK, Gemini |
| Document processing | react-pdftotext |
| Payments | Stripe |
| Analytics | Vercel Analytics |

The repository also includes the Supabase client SDK and configuration variables.

## Getting started

### Prerequisites

- A supported Node.js version compatible with Next.js 14
- npm
- MongoDB database
- Clerk, Stripe, Supabase, and Google AI credentials as needed for the configured integrations

### 1. Clone and install

```bash
git clone https://github.com/mitesh77777/Hire-Orbit.git
cd Hire-Orbit
npm install
```

### 2. Configure environment variables

Copy the repository's `.env.example` file to `.env.local`.

```bash
cp .env.example .env.local
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Populate the variables required by your local configuration:

| Environment variable | Purpose |
| --- | --- |
| `URL` | Application base URL, such as http://localhost:3000 |
| `MONGODB_URL` | MongoDB connection string |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk public application key |
| `CLERK_SECRET_KEY` | Clerk server-side secret |
| `STRIPE_SECRET_KEY` | Stripe server-side secret |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe public application key |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous client key |
| `NEXT_PUBLIC_GOOGLE_AI_API_KEY` | Existing client-side Gemini API configuration; see security note below |

### 3. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Development commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate a production build |
| `npm start` | Start the built application |
| `npm run lint` | Run lint checks |

## Engineering considerations

HireOrbit demonstrates how document processing, generative AI, authentication, data persistence, and payments can be composed into a single full-stack product with distinct user journeys.

The current implementation is a project prototype. Before production use:

- Move Gemini requests to a server-side endpoint and store the API key in a non-public environment variable. Variables prefixed with `NEXT_PUBLIC_` are exposed to browser clients.
- Verify Gemini model availability and migrate the analyzer from its original `gemini-1.5-flash` configuration if necessary.
- Render AI-generated content safely rather than injecting unsanitized HTML.
- Use Stripe test-mode credentials during development, and review authentication, authorization, and database access policies.
- Review consent, retention, and privacy practices because resume text is sent to an external AI service. Avoid submitting sensitive personal information during testing.

Never commit real secrets or credentials.

## Future direction

Potential improvements include semantic job recommendations, recruiter analytics, server-side AI processing, more robust resume feedback evaluation, and automated integration tests.

## Contributing

Feedback, issues, and pull requests are welcome. For substantial changes, open an issue to discuss the proposal.

<div align="center">

**HireOrbit — a smarter way to discover opportunities and connect with talent.**

</div>

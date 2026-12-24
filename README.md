# ResumeCraft: AI Resume Builder

Fill in your details, get suggestions from AI, watch the resume take shape next to the form, and share it with a link. Built with Next.js, TypeScript, MongoDB and the Gemini API.

**[Live demo](https://ai-resume-craft.vercel.app)**

![Editing a resume in ResumeCraft, with the live preview on the right](docs/images/editor.png)

## Features

- **AI suggestions:** three versions of your summary, work experience and education texts to choose from
- **Live preview:** the resume changes while you type
- **Several resumes:** keep one per job in your dashboard
- **16 theme colors**
- **Share or download:** send a link anyone can open, or save the resume as a PDF from the browser's print window
- **Private editing:** sign-in with Clerk, and only the owner can change or delete a resume

![A finished resume with the Download and Share URL buttons](docs/images/resume.png)

The person in the pictures is made up.

## Getting started

You need [Node.js](https://nodejs.org) 22 and free accounts for [Clerk](https://clerk.com) (sign-in), [MongoDB Atlas](https://www.mongodb.com/atlas) (database) and [Google AI Studio](https://aistudio.google.com/apikey) (Gemini API key).

1. Get the code and install the packages:

   ```bash
   git clone https://github.com/exclusiveabhi/ai-resume-builder.git
   cd ai-resume-builder
   npm install
   ```

2. Copy `.env.local.example` to `.env.local` and fill it in:

   | Setting | Where to find it |
   | --- | --- |
   | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk dashboard, API keys |
   | `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Already filled in: `/sign-in` and `/sign-up` |
   | `MONGODB_URL` | MongoDB Atlas, Connect, Drivers |
   | `GEMINI_API_KEY` | Google AI Studio |

   The app doesn't start without the two Clerk keys.

3. Start it and open http://localhost:3000:

   ```bash
   npm run dev
   ```

## Built with

| Part | Technology |
| --- | --- |
| App | Next.js 14 (App Router, server actions), React 18, TypeScript |
| Design | Tailwind CSS, Radix UI |
| Sign-in | Clerk |
| Database | MongoDB with Mongoose |
| AI | Gemini API |

## Where things are

| Folder | What is inside |
| --- | --- |
| `app` | Pages: start page, sign-in, dashboard, resume editor and shared resume |
| `components` | Forms, resume preview and buttons |
| `lib/actions` | Everything that reads or saves resumes, and the AI prompts |
| `lib/models` | Database models |

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/exclusiveabhi/ai-resume-builder/issues) or send a pull request.

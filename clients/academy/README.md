# Academy Tutor

The Academy client is the student-facing Next.js app for ZingBee Ultra.
Students take placement assessments, start study sessions and manage
quest projects here. The app uses TypeScript, Radix UI and Tailwind CSS.

## Run the client

Use Node.js 20.9 or newer and npm. Follow the [platform setup](../../README.md#getting-started)
to configure the database and start the API on port 9000. A working
tutoring session also needs curriculum content and prompt templates.

In `clients/academy/.env.local`, set the browser-visible API address.

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:9000
```

From `clients/academy/`, install the locked dependencies and start Next.js.

```sh
npm ci
npm run dev -- --port 3001
```

Open [the login page](http://localhost:3001/login). Restart the development
server after changing the API address. If a Quests request starts with
`undefined/`, check that `NEXT_PUBLIC_API_URL` is set in this client's
environment file.

## Find a feature

| Route | Source |
| --- | --- |
| `/tutors/dashboard` | [Student overview](src/app/tutors/dashboard/page.tsx) |
| `/tutors/assessment` | [Placement assessment](src/app/tutors/assessment/page.tsx) |
| `/tutors/study-session` | [Study session](src/app/tutors/study-session/page.tsx) |
| `/quests/my-projects` | [Quest projects](src/app/quests/my-projects/page.tsx) |

Run `npx tsc --noEmit` to check types and `npm run build` to create the
production build.

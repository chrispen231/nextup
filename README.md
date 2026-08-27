# NextUp

NextUp is a football talent and recruitment platform built to help Liberian players become discoverable while making recruitment safer and more accountable.

The platform connects players with clubs, scouts, and agents through verified profiles, video clips, trials, messaging, and football data. Its safety model includes role-based access and administrative review for recruitment activity.

## Product areas

- **Player profiles** — digital scouting profiles for players and organizations
- **Discovery feed** — browse football clips and highlight reels
- **Trials** — publish and manage recruitment opportunities
- **LFA centre** — standings, fixtures, and football statistics
- **Inbox** — communication between players, clubs, scouts, and agents
- **Upload** — manage player video clips
- **Admin and audit** — verify actors and review suspicious activity
- **WhatsApp bridge** — share clips with prospective contacts

The current route structure includes `/dashboard`, `/feed`, `/players`, `/trials`, `/upload`, `/lfa`, `/admin`, `/login`, and `/register`.

## Technology

- Next.js 16 with the App Router
- React 19
- TypeScript
- Supabase for authentication and Postgres data
- Tailwind CSS
- Vercel deployment

Live application: [next-up-topaz.vercel.app](https://next-up-topaz.vercel.app)

## Getting started

### Requirements

- Node.js 20 or newer
- A Supabase project

### Install and run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Useful scripts:

```bash
npm run lint
npm run build
npm run start
```

### Environment variables

Create a local `.env.local` file with the public Supabase settings used by the application:

```env
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Never commit service-role keys, database passwords, or other secrets.

## Database setup

The repository includes SQL setup files for the current Supabase schema. Apply the base schema first, then apply the feature-specific scripts in the order documented by your deployment process.

The core `actors` table models the main roles in the platform: `PLAYER`, `AGENT`, `SCOUT`, `CLUB`, and `ADMIN`. Actor status is tracked as `UNVERIFIED`, `PENDING`, `VERIFIED`, or `REJECTED`.

## Security principles

NextUp deals with identity, recruitment, and potentially sensitive athlete information. Before production use:

1. Keep Supabase Row Level Security enabled on every user-owned table.
2. Test each role's read and write permissions with separate accounts.
3. Do not expose service-role credentials in browser code.
4. Add audit logging for verification, recruitment, and administrative actions.
5. Validate uploads and restrict file type, size, and storage access.
6. Avoid storing sensitive personal information unless it is required and protected.

## Roadmap

- Add a public product landing page and onboarding walkthrough
- Document the complete migration order and environment setup
- Add unit and end-to-end tests for auth, roles, uploads, and trials
- Add seed/demo data so reviewers can explore the product safely
- Add monitoring and error reporting for production deployments

## Contributing

Issues and pull requests are welcome. For changes involving authentication, permissions, uploads, or athlete data, include the security implications and test coverage in the pull request description.

## License

No license has been selected yet. Add one before accepting external contributions or allowing reuse.

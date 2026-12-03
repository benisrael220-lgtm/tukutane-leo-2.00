# TUKATE LEO — Website Starter

**Slogan:** KWANI SIII HUDU?  
**Positioning:** An 18+ social networking, dating and public-hangout discovery community.

## What's included

- Responsive dark interface with orange brand accents
- 18+ confirmation gate (front-end demonstration only)
- Home feed with post categories, likes and saved posts
- Online people strip (sample data in demo mode)
- Discover people with search and interest filters
- Connection-request interaction (demo)
- Events and group plans with RSVP interactions
- Profile editing in the current browser
- Demo inbox, safety guidelines, reporting entry point
- Local browser persistence using `localStorage`
- Supabase SQL starter schema with Row Level Security policies

## Run it locally

1. Extract the ZIP.
2. Open the `tukate-leo` folder.
3. Double-click `index.html`, or use VS Code Live Server.
4. Confirm the 18+ prompt to enter.
5. Try creating a post, saving/liking posts, filtering people and creating an event.

The demo stores data in the browser where it is opened. It is not a live multi-user service.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository named `tukate-leo`.
2. Upload `index.html`, `styles.css`, `app.js` and this README. Keep `supabase-schema.sql` in the repository for backend setup.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish and open the URL it provides.

You can also deploy the folder to Netlify: log in, choose **Add new site → Deploy manually**, then drag the extracted folder into the deploy area.

## Turn the demo into a real multi-user platform with Supabase

The current website is a front-end prototype. To make real accounts, shared posts, presence and private messaging:

1. Create a Supabase project.
2. Open the SQL Editor and run `supabase-schema.sql`.
3. Enable Supabase Auth providers you intend to support (email/password is a good starting point).
4. Configure email verification, password reset, abuse prevention and a compliant age-assurance process.
5. Create a public storage bucket for profile avatars only, with strict upload limits and policies. Keep private message attachments in a private bucket if you add them.
6. Add the Supabase JavaScript client to the app and replace the local demo data functions with authenticated database queries.
7. Enable Realtime only for the tables and channels needed. Presence should be scoped and should not expose a member's precise location.
8. Test every Row Level Security policy with separate test accounts before launch.

### Browser configuration

For a static front-end, the Supabase project URL and **anon/publishable key** can be used in browser code. Never put a `service_role` key or database password in `app.js`, GitHub, or any client-side file. Use server-side functions for privileged moderation and verification tasks.

## Important production requirements

The 18+ checkbox in this demo is not identity or age verification. Before opening registration to the public, implement a reliable, privacy-conscious age-assurance provider and block unverified accounts from adult-only features.

Also implement:
- Privacy policy, terms, community standards and cookie notice as applicable
- Account deletion and data export
- Rate limits, spam protection and bot detection
- Report, block, mute and moderation queues
- Moderator roles with least-privilege access and audit logs
- Block-aware search, recommendations, comments and messaging
- Consent and safety prompts for meeting people offline
- Public meetup recommendations only; do not reveal live precise location
- Clear event cost, venue and organizer details
- Secure backups, monitoring and incident response

The demo is not a finished secure dating or messaging service. Have the database policies and age-assurance flow reviewed before production.

## Suggested next development milestones

1. Supabase authentication and real profiles
2. Shared feed, uploads, likes, comments and follows
3. Connection requests and mutual-match flow
4. Real-time messaging with block/report controls
5. Live presence with privacy controls
6. Event discovery, RSVPs and organizer tools
7. Admin/moderation dashboard
8. Privacy, accessibility, security and mobile QA

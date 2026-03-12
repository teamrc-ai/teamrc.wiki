# Web UI

The web interface at [teamrc.ai](https://teamrc.ai) handles team creation, management, and onboarding. The CLI is the primary interface; the web supports it.

## Pages

### / (Landing)

Overview of what teamrc does. Links to `/new` and `/guide/get-started`.

In production, currently redirects to `/new` (controlled by `redirect_landing` config).

### /new (Create Team)

Template picker. Shows all 12 team templates as cards with agent counts and member names. Click a template to instantly create a team and redirect to its dashboard.

If signed in, you are set as the team owner automatically.

### /teams/:id (Team Dashboard)

The main management page for a team. What you see depends on your access level:

| Access Level | Who | Can Edit |
|--------------|-----|----------|
| Owner | Signed-in user who owns the team | Yes |
| Participant | Signed-in user who is a team member | Yes |
| Viewer | Anyone, if team is public | No |
| Invite access | Anyone with a valid `?invite=CODE` URL param | Yes |
| Private gate | Not a participant, team is private, no invite | Blocked |

**Features:**
- Edit team name
- Add/remove members (from catalog or custom)
- Add/edit/remove skills (from catalog or custom)
- Generate invite codes (24hr TTL)
- Toggle public visibility (owner only)
- View participants and connected machines

### /teams/:team_id/members/:member_id (Member Detail)

Edit a single member's name, role, and soul (instructions). Toggle skills on/off. Skills with `alwaysApply: true` show as locked ("all agents").

Delete member button at the bottom.

### /guide (Guide)

Documentation with 9 tabs:

| Path | Tab |
|------|-----|
| `/guide/get-started` | Get Started |
| `/guide` | Overview |
| `/guide/concepts` | Core Concepts |
| `/guide/cli` | CLI Reference |
| `/guide/platforms` | Platforms |
| `/guide/sync` | Syncing |
| `/guide/web-ui` | Web UI Tour |
| `/guide/config` | Configuration |
| `/guide/faq` | FAQ |

### /invite/:code (Invite Link)

Validates the invite code. If valid, redirects to `/teams/:id` with access granted. If expired or invalid, shows an error page.

### /dashboard (Account Dashboard)

Requires sign-in. Shows:
- Your teams (expandable accordion with members, skills, machines)
- Your machines (name, token, last seen, team associations)
- Account actions (sign out, export data, delete account)

Machine tokens can be revoked individually.

### /auth/verify (Device Auth)

Consent screen for `teamrc login`. Four steps:
1. Sign in (if not already)
2. Enter the 8-character code shown in your terminal
3. Confirm linking
4. Success

### /terms, /privacy

Legal pages.

## Auth

Sign up/sign in via email or OAuth (GitHub, Google). Standard Phoenix authentication with session cookies.

Device auth flow connects CLI machines to web accounts without sharing credentials.

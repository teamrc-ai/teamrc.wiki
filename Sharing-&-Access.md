# Sharing & Access

## Sharing a Team

Make your team public so anyone can view and clone it:

```bash
teamrc share          # makes team public, outputs share URL
teamrc share --off    # makes team private again
```

Public teams get a shareable page at `/t/<clone_token>` showing the team composition, agents, and skills. Anyone with the link can clone it:

```bash
npx @teamrc/cli clone <clone_token>
```

Knowledge files are never shared. Skill body content is redacted on public pages.

You can also share from the web UI via the **Share** button on the team dashboard.

Sharing via the CLI requires a linked account. Run `teamrc login` first.

## Access Model

| Role | How you get it | What you can do |
|------|---------------|-----------------|
| **Owner** | Create team via web UI (signed in), or `teamrc claim <secret>` | Full control: edit, share, toggle visibility, manage invites |
| **Participant** | `teamrc join <invite-code>` | Edit agents/skills, push/pull/sync, generate invites |
| **Viewer** | Visit a public team's share link | Read-only view, can clone |

Teams are **private by default**. Only participants and owners can see a private team's page.

Ownership is optional for basic usage. To control visibility or share your team, claim ownership with `teamrc claim` (requires `teamrc login` first).

## Clone & Fork

Clone a public team to try it out, then fork it to make it your own:

```bash
teamrc clone trc_cl_...     # read-only local copy
# customize .teamrc.yaml
teamrc init                  # creates your own independent team
```

The original team is not affected. See [[Architecture]] for details on the clone/fork flow.

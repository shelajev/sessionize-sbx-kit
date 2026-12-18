# Review your saved Sessionize talks with Codex

Which talks appear on your speaker profile? Have you already written a proposal that fits an upcoming conference? Ask Codex to check your saved talks in Sessionize and draft a shorter version in chat.

## Start Sessionize in Docker Sandboxes

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with Display support and access to Codex.

Use the first command unless you sign in with Google. Both create a sandbox with its own Chromium profile and no project directory mounted. If you already created this sandbox, skip to **Start Codex**.

### Email and password (Classic Login)

```sh
sbx create codex --name sessionize-review --display --skills off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 \
  --kit docker.io/olegselajev241/sbx-sessionize:0.1.3
```

### Google sign-in

Include the [Google sign-in kit](https://hub.docker.com/r/olegselajev241/sbx-google-signin) to allow access to Google Accounts.

```sh
sbx create codex --name sessionize-review --display --skills off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 \
  --kit docker.io/olegselajev241/sbx-google-signin:0.2.2 \
  --kit docker.io/olegselajev241/sbx-sessionize:0.1.3
```

### Start Codex

```sh
sbx run --name sessionize-review
```

Chromium opens automatically on your desktop when the sandbox starts. Codex runs in your terminal.

## Check your speaker profile

Open https://sessionize.com/login in the sandbox Chromium window. Choose Classic Login for email and password, or select your usual provider. Complete sign-in yourself. The kit asks Codex to read your talks and draft in chat. You share a browser session, so Codex can still use the permissions available to your account. Keep passwords and verification codes out of chat.

Once you see your speaker dashboard, try this in Codex.

> Read my English bio from my signed-in speaker profile. Leave everything unchanged.

Then ask about your talks.

> Count my saved talks. Separate talks shown on my profile, talks left off it and archived talks. Group them by topic and flag duplicate titles.

## Adapt a talk for a conference

Give Codex the title of a saved talk and the call for speakers. The kit instructs Codex to draft in chat. You edit and submit the proposal yourself.

You can also try this example without signing in.

> My 45-minute workshop covers browser profiles, network policy and live labs. The call asks for a 20-minute beginner talk, an abstract of at most 40 words and a bio. What should I cut? Give me a title, timed outline and abstract. List any missing fields I still need to supply. Leave Sessionize unchanged.

## If sign-in stalls

Run `sbx policy log sessionize-review --type network` in another terminal on your computer to check for blocked hosts. The Sessionize kit adds `sessionize.com` and `cdn.sessionize.com` to the sandbox network policy. Other providers, such as Microsoft or LinkedIn, may need additional network access. If a host is blocked, check that it belongs to the sign-in service you chose. Only if you trust it and need it, run `sbx policy allow network --sandbox sessionize-review HOSTNAME:443` with the exact hostname from the log. This gives every process in the sandbox access to that host.

[Sessionize kit source](https://github.com/shelajev/sessionize-sbx-kit) · [Chromium kit](https://hub.docker.com/r/olegselajev241/sbx-chromium-display)

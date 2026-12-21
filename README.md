# Sessionize in Docker Sandboxes

The Sessionize kit adds network access to Sessionize and its static assets for sandbox Chromium.

## Start Sessionize in Docker Sandboxes

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with Display support and access to Codex.

Use the first command unless you sign in with Google. Both create a sandbox with its own Chromium profile and no project directory mounted. If you already created this sandbox, skip to **Start Codex**.

### Email and password (Classic Login)

```sh
sbx create codex --name sessionize-review --display --skills off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 \
  --kit docker.io/olegselajev241/sbx-sessionize:0.1.5
```

### Google sign-in

Include the [Google sign-in kit](https://hub.docker.com/r/olegselajev241/sbx-google-signin) to allow access to Google Accounts.

```sh
sbx create codex --name sessionize-review --display --skills off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 \
  --kit docker.io/olegselajev241/sbx-google-signin:0.2.4 \
  --kit docker.io/olegselajev241/sbx-sessionize:0.1.5
```

### Start Codex

```sh
sbx run --name sessionize-review
```

Chromium opens automatically on your desktop when the sandbox starts. Codex runs in your terminal.

## Sign in to Sessionize

Open https://sessionize.com/login in the sandbox Chromium window. Choose Classic Login for email and password, or select your usual provider. Complete sign-in yourself. You share a browser session, so Codex can still use the permissions available to your account. Keep passwords and verification codes out of chat.

## If sign-in stalls

Run `sbx policy log sessionize-review --type network` in another terminal on your computer to check for blocked hosts. The Sessionize kit adds `sessionize.com` and `cdn.sessionize.com` to the sandbox network policy. Other providers, such as Microsoft or LinkedIn, may need additional network access. If a host is blocked, check that it belongs to the sign-in service you chose. Only if you trust it and need it, run `sbx policy allow network --sandbox sessionize-review HOSTNAME:443` with the exact hostname from the log. This gives every process in the sandbox access to that host.

[Sessionize kit source](https://github.com/shelajev/sessionize-sbx-kit) · [Chromium kit](https://hub.docker.com/r/olegselajev241/sbx-chromium-display)

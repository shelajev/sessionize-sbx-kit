# Review your saved Sessionize talks with Codex

I wanted to know how many of my talks appeared on my Sessionize profile and how many I'd saved on the same topic. I signed in, asked Codex to read my bio to check it had the right account, then closed the window while it counted my talks.

The Sessionize kit gives Codex instructions for reviewing talks and lets it reach Sessionize and its content server. Chromium runs inside Docker Sandboxes (SBX) with its own profile. You and Codex share that browser. Your everyday browser stays separate.

## Choose a window before you start

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with Display support and access to Codex. Run this in a terminal on your Mac to try the detachable window.

```sh
sbx run codex --name sessionize-review --display \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.1.1 \
  --kit docker.io/olegselajev241/sbx-google-signin:0.2.1 \
  --kit docker.io/olegselajev241/sbx-sessionize:0.1.0 \
  --kit-arg detachableDisplay=true
```

Prefer a regular window? Remove the last line and the trailing backslash on the preceding line, or set `--kit-arg detachableDisplay=false`. That's the default. Codex can use Chromium in either mode. The experimental detachable display handles one window, so use the regular window if your login needs popups.

## Sign in yourself

In regular mode Chromium opens on your desktop. In detachable mode it starts out of sight. In either mode, tell Codex what you need.

> Open https://sessionize.com/login in the sandbox browser. Show me the window if it's hidden and wait while I sign in.

My detachable window reused a previous sign-in. If Sessionize asks you to sign in, choose Google and complete the steps yourself. Keep passwords and verification codes out of chat. The agent can use the permissions available in this browser session.

When you see your speaker dashboard, try this prompt.

> Read my English bio from my signed-in speaker profile. Leave everything unchanged.

If sign-in stalls, run `sbx policy log sessionize-review --type network` on your computer to check for blocked hosts. The Sessionize kit adds only `sessionize.com` and `cdn.sessionize.com`. The [Google sign-in kit](https://hub.docker.com/r/olegselajev241/sbx-google-signin) supplies the Google destinations.

## Count your talks while the window is closed

In detachable mode, click the red close button on the outer Mac window. Chromium stays open inside SBX. Closing a tab inside Chromium still closes that tab. In regular mode, leave the window open.

> Count my saved Sessionize talks. Separate talks shown on my profile, talks left off it and archived talks. Group them by topic and flag duplicate titles. Don't edit anything.

Codex reads the same tabs through Chrome DevTools MCP inside SBX while the window is hidden. Ask it to show the browser again when you want to compare the counts with the list on screen.

In detachable mode you can also control the window from a second terminal on your Mac. To check whether the window is visible, run this command.

```sh
sbx exec sessionize-review sbx-chrome display-status
```

The status reads `attached` when the window is on your desktop and `hidden` when it's off screen. To bring the window back, run `sbx exec sessionize-review sbx-chrome show`. To put it away, run `sbx exec sessionize-review sbx-chrome hide`. Stopping the sandbox ends the live session.

## Turn a workshop into a shorter talk

You can also try this example without signing in.

> My 45-minute workshop covers browser profiles, network policy and live labs. The call asks for a 20-minute beginner talk, an abstract of at most 40 words and a bio. What should I cut? Give me a title, timed outline, abstract and missing fields. Leave Sessionize unchanged.

For a real proposal, name a saved talk and paste the call requirements. The kit instructs Codex to draft in chat. You edit and submit the proposal yourself.

[Source and sandbox configuration](https://github.com/shelajev/sessionize-sbx-kit)

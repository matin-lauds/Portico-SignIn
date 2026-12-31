# Portico Sign-In

Use this Agent Skill to design and review sign-in, registration, verification and recovery screens around your existing identity service. The offline prototype lets you try alternate methods, form validation and keyboard navigation with fictional data.

[Skill instructions](portico-signin/SKILL.md) · [Visual reference](#visual-reference) · [Noncommercial license](#license)

## Install the skill

From the target project, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or newer. Choose your agent when prompted.

```sh
npx skills add matin-lauds/Portico-SignIn --skill portico-signin
```

For a specific agent, append `-a codex` or `-a claude-code`. To install manually, copy the whole [`portico-signin/`](portico-signin/) folder. Check for `.agents/skills/portico-signin/SKILL.md` in Codex or `.claude/skills/portico-signin/SKILL.md` in Claude Code. Other [compatible agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) may use a different directory. If upgrading from a differently named copy, disable it after verifying the new installation to avoid duplicate matches.

The sample runs independently of your application. If your assistant can read local files but has no skill installer, ask it to read [SKILL.md](portico-signin/SKILL.md) and follow the linked references for your task.

## Try it

In Codex, try the following prompt. In Claude Code, start it with `/portico-signin` instead.

> $portico-signin Review our sign-in and recovery screens. Keep the existing identity SDK. Test a pasted code with a leading zero and returning from a canceled passkey prompt.

Check the return destination and keyboard focus for each step. The agent should distinguish simulated interactions from verified server responses.

## Visual reference

![Portico's offline sign-in screen with email, account creation and alternate sign-in methods](portico-signin/references/preview.png)

[Open the prototype](#open-the-prototype) with fictional values to explore the other screens.

### Typography

The form uses a 1rem body, 1.375rem heading and semibold buttons. The introduction scales up to 3rem on desktop. Scope `--auth-font` to `.auth-preview`. The font stack is `"Times New Roman", "Skill Tinos", "Noto Serif SC", "Source Han Serif SC", "Songti SC", serif`.

The [local stylesheet](portico-signin/assets/fonts/tinos.css) maps the bundled Latin Tinos Regular to 400 and Bold to 600–700. Keep the `fonts/` directory intact. Other families use the fonts available on the device.

## Demo files and guides

[Prototype](portico-signin/assets/index.html) · [Visual system](portico-signin/references/visual-system.md) · [Flow patterns](portico-signin/references/flow-patterns.md) · [Integration contract](portico-signin/references/integration.md) · [Review checklist](portico-signin/references/review-checklist.md)

> **Visual preview only.** Use fictional addresses, passwords and codes. The demo sends no messages, requests no device credentials, creates no accounts and issues no sessions. Never deploy the preview as a sign-in page.

## Open the prototype

```sh
git clone https://github.com/matin-lauds/Portico-SignIn.git
cd Portico-SignIn
```

Open `portico-signin/assets/index.html` in a modern browser. All resources live in [assets/](portico-signin/assets/). No server or dependency installation is required.

| Flow | Try this | Expected behavior |
| --- | --- | --- |
| Sign-in | Enter `demo@example.test`, select **Continue**, enter a fictional password, and select **Sign in**. | Additional verification accepts a six-digit text value, including pasted codes with leading zeros. Seven digits must be rejected intact. |
| Registration | Select **Create account**, enter a fictional email and different passwords, and select **Preview verification**. | An error appears at confirmation and clears when you edit either password. Matching values lead to Verify email. |
| Recovery | On the password screen, select **Forgot password?**, then **Preview code step** and **Preview reset**. | A sample code leads to a new password and confirmation. Cancel returns to sign-in. |
| Passkey | Under **Other methods**, choose **Preview passkey**, then **Preview prompt**. | A dialog explains the simulated prompt. Close it to try another method. |
| External provider | Choose **Continue with provider**, then **Preview callback**. | A simulated callback reaches completion without leaving the page. |

The registration screen includes a placeholder policy dialog. **Resend code (preview)** displays a status message. **Preview finished** ends the demonstration. [preview.js](portico-signin/assets/preview.js) resets the form and rebuilds its fields between steps.

## Adapt the design

### Presentation and inputs

- Map [auth.css](portico-signin/assets/auth.css) variables such as `--canvas`, `--surface`, `--accent`, `--focus` and `--error` to the host palette. Keep the `.auth-preview` scope and retain supported themes.
- At 720 px and below, the two-column layout stacks and the illustration disappears. Review reduced motion, reduced transparency and forced colors.
- Keep labels visible. The email, password, new password and code fields use `username`, `current-password`, `new-password` and `one-time-code` autocomplete hints. Treat codes as text.
- Consult [flow patterns](portico-signin/references/flow-patterns.md) for consent and sensitive-action verification. Replace all policy placeholders with the host’s approved content and controls.

### Connect the identity service

The `states` object in [preview.js](portico-signin/assets/preview.js) controls the local sequence. In an application, let the existing SDK or server response determine the next step.

| Stage | Interface | Identity service |
| --- | --- | --- |
| Start sign-in or registration | Show progress, prevent duplicate submissions and offer a way back | Evaluate the identifier and enrollment policy, then return available methods |
| Email or authenticator code | Support paste, expiry feedback and resend status | Bind the challenge to its purpose and session, enforce expiry, attempt limits and single use |
| Passkey or external sign-in | Separate cancellation, errors, retries and alternatives | Initiate and verify the real ceremony or callback and confirm session state |
| Recovery or sensitive action | Explain consequences and allow cancellation | Verify recovery or recent authentication and authorize the operation |

## Verification

With Node.js installed, run `node --check portico-signin/assets/preview.js`. Complete registration and back navigation by keyboard. Test Esc, password visibility, code paste, narrow screens and 200% zoom. Integration tests should separately cover timeouts, duplicate requests, failed callbacks and expired sessions.

## GitHub Packages

For projects that use npm, [configure GitHub Packages authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry#authenticating-to-github-packages) with `read:packages`. Add this scope to your project’s `.npmrc` and keep credentials in your user configuration.

~~~ini
@matin-lauds:registry=https://npm.pkg.github.com
~~~

~~~sh
npm install @matin-lauds/portico-signin
~~~

To install the skill manually, copy `node_modules/@matin-lauds/portico-signin/portico-signin/` into your agent’s skills directory. You can also [download a release ZIP](https://github.com/matin-lauds/Portico-SignIn/releases) without registry credentials.

## License

[Noncommercial License 1.0](LICENSE) · Copyright © 2026 Amireux ([@matin-lauds](https://github.com/matin-lauds)).

You may install, use, adapt and share this version for noncommercial purposes under the license. **Commercial use requires prior written permission.** Contact [@matin-lauds](https://github.com/matin-lauds) with the intended use, distribution and duration. Earlier versions retain their original terms.

The bundled [Tinos](https://fontsource.org/fonts/tinos) files from `@fontsource/tinos` 6.0.2 retain their separate [SIL Open Font License 1.1](portico-signin/assets/fonts/OFL.txt).

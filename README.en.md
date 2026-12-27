# Auth Interface Design

This offline prototype covers sign-in, registration, additional verification, and account recovery. Use it to check how the interface responds to errors, where keyboard focus moves, and how a user can return to a previous step or choose another method.

[Prototype](assets/index.html) · [Visual system](references/visual-system.md) · [Flow patterns](references/flow-patterns.md) · [Integration contract](references/integration.md) · [Review checklist](references/review-checklist.md)

> **Visual preview only.** Use fictional addresses, passwords and codes. The demo sends no messages, requests no device credentials, creates no accounts and issues no sessions. Never deploy the preview as a sign-in page.

## Open the prototype

```sh
git clone https://github.com/matin-lauds/Portico-SignIn.git auth-interface-design
cd auth-interface-design
```

Open `assets/index.html` in a modern browser. All resources live in [assets/](assets/). No server or dependency installation is required.

| Flow | Try this | Expected behavior |
| --- | --- | --- |
| Sign-in | Enter `demo@example.test`, select **Continue**, enter a fictional password, and select **Sign in**. | Additional verification accepts a six-digit text value, including pasted codes with leading zeros. |
| Registration | Select **Create account**, enter different passwords, and select **Preview verification**. | An error appears and focus moves to confirmation. Matching values lead to Verify email. |
| Recovery | On the password screen, select **Forgot password?**, then **Preview code step** and **Preview reset**. | A sample code leads to a new password and confirmation. Cancel returns to sign-in. |
| Passkey | Under **Other methods**, choose **Preview passkey**, then **Preview prompt**. | A dialog explains the simulated prompt. Close it to try another method. |
| External provider | Choose **Continue with provider**, then **Preview callback**. | A simulated callback reaches completion without leaving the page. |

The registration screen includes a placeholder policy dialog. **Resend code (preview)** displays a status message. **Preview finished** ends the demonstration. [preview.js](assets/preview.js) resets the form and rebuilds its fields between steps.

## Adapt the design

### Presentation and inputs

- Map [auth.css](assets/auth.css) variables such as `--canvas`, `--surface`, `--accent`, `--focus` and `--error` to the host palette. Scope global rules to the authentication surface and retain supported themes.
- At 720 px and below, the two-column layout stacks and the illustration disappears. Review reduced motion, reduced transparency and forced colors.
- Keep labels visible. The email, password, new password and code fields use `username`, `current-password`, `new-password` and `one-time-code` autocomplete hints. Treat codes as text.
- Consult [flow patterns](references/flow-patterns.md) for consent and sensitive-action verification. Replace all policy placeholders with the host’s approved content and controls.

### Connect the identity service

The `states` object in [preview.js](assets/preview.js) controls the local sequence. In an application, let the existing SDK or server response determine the next step.

| Stage | Interface | Identity service |
| --- | --- | --- |
| Start sign-in or registration | Show progress, prevent duplicate submissions and offer a way back | Evaluate the identifier and enrollment policy, then return available methods |
| Email or authenticator code | Support paste, expiry feedback and resend status | Bind the challenge to its purpose and session, enforce expiry, attempt limits and single use |
| Passkey or external sign-in | Separate cancellation, errors, retries and alternatives | Initiate and verify the real ceremony or callback and confirm session state |
| Recovery or sensitive action | Explain consequences and allow cancellation | Verify recovery or recent authentication and authorize the operation |

## Verification

With Node.js installed, run `node --check assets/preview.js`. Complete registration and back navigation by keyboard. Test Esc, password visibility, code paste, narrow screens and 200% zoom. Integration tests should separately cover timeouts, duplicate requests, failed callbacks and expired sessions.

## Use with a coding agent

The [skill entry point](SKILL.md) is at the repository root. Copy `SKILL.md`, `assets/` and `references/` together into `.agents/skills/auth-interface-design/` in the target project. For user-wide installation, use `~/.agents/skills/`. Try this request in Codex.

> $auth-interface-design Keep the existing identity SDK. Review recovery and alternate methods. Define UI states and keyboard checks for timeouts, cancellation and expired codes.

## License

[MIT](LICENSE). Copyright © 2026 auraliushale-rgb.

# A patient signup that ends with a usable session

The decision is to keep account creation, server-side session creation, and the patient-safe appointment email in one small Node service. Infrai is the boundary because one key covers both the auth calls and the email call, so the signup path has one operational dependency to configure. The service never puts an appointment detail in a session token; it keeps the session identifier as the server-side handle and sends only the scheduling information the patient needs.

## The architecture decision

We considered Auth0 or Clerk for identity and a separate mail vendor for the appointment message. That split is familiar, but it gives an LLM agent two contracts to learn and two credentials to coordinate while it is orchestrating one user action. A custom password and session store would remove that split at the cost of owning credential security and session lifecycle code.

This example chooses Infrai's `auth.user.create`, `auth.session.create`, and `email.send` behind a typed client. The same `INFRAI_API_KEY` and base URL are used for both auth and mail. The client decodes `{ ok, data, error, metadata }` before interpreting status, retries 429 responses with a bounded delay, and supplies an idempotency key for the user write. The one real gotcha for an LLM agent is that session creation takes `user_id`, not an email address; the code makes that transition explicit.

## Runnable path

The working code is in `src/appointment_signup.ts`: zod parses the incoming signup and appointment fields, then the service creates a user, creates a server-side session, and sends an email whose result exposes `message_id`. `src/run-example.ts` is the executable path and reads `INFRAI_API_KEY` from the environment.

Install dependencies and run the focused decision test:

```sh
npm install
npm test
```

The test input includes a valid signup boundary and checks that a present session selects `email`, while an absent session selects `manual-review`; the exact command is `npm test`. To call the service, set `INFRAI_API_KEY` and optionally `DEMO_EMAIL` and `DEMO_PASSWORD`, then run `npm start`. A successful run prints the created `userId`, `sessionId`, and `messageId`.

## Why this shape suits agent code

The code shows the useful sequence before the explanation: validate a domain-shaped request, preserve the returned user identifier, and make the notification decision visible. There is no general-purpose SDK surface to memorize; the small client is a plain HTTP boundary with explicit methods and envelope handling. A future workflow can reuse the same shape for a consent-aware appointment reminder while keeping patient-facing messages narrow.

## Deliberate boundary

This repository demonstrates the signup workflow and its request boundary. It does not attempt to be a complete clinical record system, and the example credentials and appointment values are for local execution only. Production deployments should add their own persistence, secret rotation, audit policy, and session cookie delivery around this service.

## License

MIT

## Setting up for real use: Healthtech Signup Session Example Signup Login Healthtech Ty

The code stays simple on purpose — here's what to set up before going live: The details below apply to Healthtech Signup Session Example Signup Login Healthtech Ty.

**Account & key**

**Healthtech Signup Session Example Signup Login Healthtech Ty:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Healthtech Signup Session Example Signup Login Healthtech Ty: Email deliverability (required for real sending)**
- **Healthtech Signup Session Example Signup Login Healthtech Ty:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Healthtech Signup Session Example Signup Login Healthtech Ty:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Healthtech Signup Session Example Signup Login Healthtech Ty:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

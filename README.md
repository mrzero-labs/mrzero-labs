# Justin - Building Encrava

I'm 22, based in Germany, and I've been writing code for as long as I can remember.

I started with a FiveM server during my vocational diploma in IT (IT specialist),
learned Lua, and ran it as a self-employed side project while still in school.
After that I got into reselling digital products for a while - until I realized it
wasn't going anywhere and wasn't something I actually cared about.

What I do care about: privacy. At some point it became impossible to ignore that
personal data had turned into a currency. Not just for strangers - for me too.
So I decided to do something about it.

---

## Encrava

Encrava is a privacy-first software suite for individuals and businesses who take
data protection seriously.

The problem with existing solutions is simple: either they sell your data, or
they're so locked down that no developer can use them, audit them, or integrate
them into their own stack. Encrava sits exactly in the middle - open enough to
be trusted, complete enough to be useful.

The server never sees your data. Not because we claim it, but because the
architecture makes it impossible. All encryption happens client-side, in your
browser, before anything leaves your device. We will never see your files,
documents, or keys. That's not a policy - it's how it's built.

That said, Encrava has values. Before any file is processed, a local scan runs
on your device. We're not building a platform where illegal content gets uploaded
behind a privacy shield. We're building something that protects people - and
that line will never move.

Servers are located in Europe, Germany where possible. We exceed legal minimum
requirements by a significant margin - not because we have to, but because
anything less isn't worth building.

**Currently live:**
- Encrava Send - encrypted file sharing with expiry, password protection, and burn-after-reading
- Encrava Convert - free, client-side file converter (images, video, audio, documents, archives - nothing leaves your device)

**Coming eventually:**
- Encrava Docs
- Encrava Sign
- Encrava Mail - the biggest one. A complete end-to-end encrypted mail environment, built from scratch.

The roadmap depends on whether I stay solo or get help. More on that below.

---

## Open Source Modules

Parts of Encrava will be released as standalone open-source libraries over time.

Not everything - and that's intentional. The modules we open are the ones
where transparency directly serves the user: the encryption layer, the conversion
engine, the building blocks that other developers can verify, audit, and build on
themselves. The application logic stays closed because that's what keeps the
product alive and fundable.

We open what should be trusted. We protect what needs to sustain.

No external audits yet. No certifications beyond what's required. Both will come
as Encrava generates enough revenue to fund them properly. Until then, the code
is the argument.

---

## Stack

  **Languages**
  TypeScript, JavaScript, Lua, SQL, HTML, CSS, some Python when I have to

  **Frontend**
  Next.js (App Router), React, Tailwind CSS, Shadcn/ui, Framer Motion, next-intl

  **Backend**
  Node.js, Next.js API Routes, Supabase Edge Functions, Cloudflare Workers

  **Database & Storage**
  PostgreSQL (via Supabase), Row Level Security, Supabase Storage, Cloudflare R2

  **Auth & Payments**
  Supabase Auth, Stripe (Subscriptions, Webhooks, Lifetime Deals)

  **Cryptography & Security**
  WebCrypto API, ChaCha20-Poly1305, AES-256-GCM, CRYSTALS-Kyber-1024, Argon2id

  **Infrastructure**
  Cloudflare (CDN, Workers, DNS), Amazon SES, Docker, Vercel, Bun

  **Other**
  FFmpeg.wasm, pdf-lib, JSZip, Web Workers, WebAssembly

---

## Working on Encrava

Right now it's just me. I have high standards and I'm not interested in lowering
them to ship faster. I'm proud of what I've built so far as a solo developer.

At some point I'd like to bring in people I already know and trust - not
strangers. If you're a developer who wants to contribute code, improvements, or
bug reports, you're welcome to open a PR or reach out through the repositories.
But I'm not looking for collaborators or team members from the outside right now.

---

## Supporting Encrava

Encrava needs to fund itself to keep running and to eventually pay for the audits,
infrastructure, and everything else that comes with building something serious.

If you want to support the project financially, you're welcome to - but don't
feel obligated. Encrava isn't going anywhere either way.

## Links

  - [encrava.com](https://encrava.com)
  - [GitHub](https://github.com/mrzero-labs)

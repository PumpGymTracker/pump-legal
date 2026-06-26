# Pump — Privacy Policy

**Last updated:** June 21, 2026

This Privacy Policy explains what information Pump ("we", "us", "the app") collects, how we use it, who can see it, and what choices you have. We've tried to write this in plain English instead of legalese.

If anything is unclear, email us at **pumpgymtracker@gmail.com** and we'll explain.

---

## 1. Who we are

Pump is a fitness tracking app for iPhone. The app lets you log workouts, see your training mapped onto a body heatmap, rank up across muscle groups, and share progress with friends you add.

We are the developer of Pump. We are not affiliated with any other company.

---

## 2. What we collect

### When you create an account
- **Email address** — used to sign in and recover your account
- **Username** — chosen by you, shown to friends and on leaderboards
- **Password** — hashed by our authentication provider (Supabase). We never store or see your raw password
- **Profile photo** — optional, only if you upload one

### As you use Pump
- **Workouts** — exercises you log, including sets, reps, weight, and dates
- **Posts** — photos you upload, captions you write
- **Comments and reactions** — text you leave on posts, emoji reactions you tap
- **Friend connections** — who you've added as a friend
- **Block list** — users you've chosen to block
- **Reports** — content reports you submit
- **Preferences** — your weight unit (lb or kg), goal, training frequency, pinned PR exercise
- **Derived stats** — totals, streaks, ranks computed from your workouts

### What we **don't** collect
- We don't use third-party analytics or tracking SDKs
- We don't show ads, so we don't collect ad-targeting data
- We don't track you across other apps or websites
- We don't access your contacts, location, microphone, or anything else not listed above

---

## 3. How we use it

We use the data above to:
- Run your account (sign in, sync across devices)
- Show your workouts, ranks, streaks, and PRs back to you
- Share posts and stats with friends you've added
- Let friends comment and react on your posts
- Enforce safety features (block, report)
- Improve the app based on bugs or issues we observe (with no tracking SDKs in play, this happens at the database level only — we'd review aggregate data, not individual users)

---

## 4. Who can see your data

**By default, only you.**

Posts, comments, reactions, profile stats, and workout-derived data are visible to friends you've explicitly added. This is enforced server-side using row-level security on our database — nobody else can read your content, even if they wanted to.

Comments and reactions on a post are visible to other people who can already see that post (i.e., other friends of the post owner).

We do not sell or rent your data to anyone, ever.

---

## 5. Where your data is stored

Pump's backend is hosted on **Supabase** ([supabase.com](https://supabase.com)). Supabase is an established cloud provider that handles authentication, database storage, and image hosting on our behalf. Their infrastructure is hosted on industry-standard providers (AWS).

Photos you post are stored in a private storage bucket. We generate short-lived signed URLs so the iOS app can display them to authorized viewers; the underlying files are not publicly accessible by URL.

---

## 6. Your choices and rights

You can, at any time, from within the Pump app:

- **View your data** — your profile, workouts, posts, and stats are visible to you in the app
- **Update your data** — edit your profile photo, change your weight unit, update your pinned PR
- **Block another user** — Profile → Blocked Users, or via the menu on their profile / their content
- **Report content** — three-dot menu on any post or comment
- **Delete your account** — Profile → Delete Account. This permanently wipes your profile, workouts, posts, comments, reactions, friendships, block list, and your authentication record. Your email can then be reused to create a new account.

We process deletion requests immediately when you tap "Delete Forever." There is no waiting period and no grace period — the deletion happens server-side as soon as the request is received.

---

## 7. Data retention

We keep your data as long as your account exists. When you delete your account, we delete your data immediately as described above.

Content reports are kept indefinitely so we can act on patterns of abuse, but they are not associated with your account once you've deleted it (your reporter ID becomes orphaned).

---

## 8. Children's privacy

Pump is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you are a parent or guardian and believe your child has signed up for Pump, please email us at **pumpgymtracker@gmail.com** and we will delete the account.

---

## 9. Security

Passwords are hashed using industry-standard methods by our authentication provider. Network traffic between the app and our backend is encrypted in transit (TLS).

That said, no system is perfectly secure. If we ever discover a breach affecting your data, we will notify affected users without unreasonable delay.

---

## 10. International users

Pump can be used worldwide. Your data is stored on our backend's infrastructure, which may be located outside your country. By using Pump you consent to your data being processed in those regions.

If you are in the European Economic Area or the UK, you have specific rights under GDPR (access, correction, erasure, portability, objection). The "delete account" and "view your data in-app" affordances cover most of these; for anything else, email us.

If you are in California, you have specific rights under the CCPA. We do not sell your personal information, so the right to opt out of sale is not applicable.

---

## 11. Third parties

The only third party we share data with is our backend provider, Supabase, as described above. Supabase processes your data on our behalf under a data-processing agreement.

We do not share your data with advertisers, data brokers, or marketing companies.

---

## 12. Changes to this policy

If we make material changes to this policy, we'll update the "Last updated" date at the top and notify users via the in-app policy screen. Minor wording changes may happen without a notice.

---

## 13. Contact

Questions, complaints, or data requests:

**Email:** pumpgymtracker@gmail.com

We aim to respond within 7 business days.

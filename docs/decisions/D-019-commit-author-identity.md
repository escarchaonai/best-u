# D-019 — Commit author identity

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Elicitation, questions 2 and 3 of the first-push questions |
| Related | D-012 (public repository) |

**Context:** The repository is public (D-012). Each commit shows the author name and email to all readers.

## Question 1: Which email signs the commits?

**Research:** Bots collect email addresses from public commits. After a push, the email stays in the history, and forks and caches keep it. A GitHub noreply address links commits to the profile in the same way as a real address. Source: [GitHub Docs — Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address).

| Option | Advantages | Disadvantages |
|---|---|---|
| A) GitHub noreply address (recommended) | Commits link to the profile. No real email is public. | None for this project. |
| B) Personal email | Commits link to the profile. | The email is public permanently. Spam and phishing risk. |

**Selected:** A — GitHub noreply address of the account `escarchaonai`.

## Question 2: Which author name appears in the commits?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Real name | Professional. A recruiter links the work to the person. | The name is public. |
| B) GitHub username | More anonymous. | A recruiter must open the profile to know the person. |

**Selected:** A — Real name: `Tomas Escartin`.

**Reason:** A name does not attract spam, and it helps goal G2.

## Consequences

- The identity is set in the **repository** Git configuration only. Other projects do not change.
- Recommended for the owner (account settings, done by the owner): in GitHub **Settings → Emails**, turn on "Keep my email addresses private" and "Block command line pushes that expose my email".

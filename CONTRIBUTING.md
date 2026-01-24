# FURO Labs Global Contribution Guidelines

Welcome to the **FURO Labs** engineering ecosystem. We prioritize pragmatic engineering, senior-led development, and high-performance digital products. This guide is designed to ensure that our collaborative process remains efficient and our codebases stay maintainable.

These guidelines apply to all repositories within the **FURO Labs** organization.

---

## Version Control and Branching Standards

To maintain a conflict-free history and high code quality, we follow strict version control standards.

### Technical Reference

* [Branch Naming Best Practices](https://gist.github.com/jefffederman/1d492f98b8e3913a75ca)
* [Conventional Commits Specification](https://www.conventionalcommits.org/)

### Workflow Rules

* **Branch Isolation:** Always create a separate branch for each feature, fix, or documentation change. Use standardized prefixes: `feat/`, `fix/`, `docs/`, or `refactor/` (e.g., `feat/ai-integration`).
* **Main Branch Integrity:** Committing directly to the `main` branch is strictly prohibited.
* **Atomic Commits:** Keep commits small and focused. To maintain a readable production timeline, commits may be squashed during merge operations at the maintainer's discretion.

---

## Pull Request (PR) Requirements

* **Scope:** Do not combine multiple unrelated changes in a single PR. Each PR should address one specific issue or feature set.
* **Targeting:** PRs should be opened from your working branch into the `main` branch (or the designated development branch) of the FURO Labs repository.
* **Documentation:** Provide a concise summary of changes. If the PR modifies AI flows or Genkit configurations, explicitly state this in the description.
* **Standard Procedures:** For detailed steps on the mechanics of a PR, refer to the [GitHub Pull Request Guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests).

---

## Technical Quality Checklist

Ensure your contribution meets the FURO Labs quality bar before submission:

* [ ] **Local Execution:** Code runs without errors in the local development environment (`npm run dev`).
* [ ] **Type Safety:** Passes all TypeScript type-checking (`npm run typecheck`).
* [ ] **Linting:** Passes ESLint and project-specific styling checks (`npm run lint`).
* [ ] **Security:** No secrets, API keys, or Firebase credentials are included in the commit history (utilize `.env.local`).
* [ ] **Synchronization:** The branch is rebased or merged with the latest upstream changes.
* [ ] **Authorization:** The relevant issue has been officially assigned to you.

---

## Organizational Policies

### Contribution Priority

To ensure product roadmap integrity, contributions are reviewed in the following order:

1. **Internal Development Team:** Core **FURO Labs** engineers and project owners.
2. **Authorized Partners:** Direct stakeholders and authorized collaborators.
3. **External Contributors:** Community members are welcome. If an issue remains unassigned for more than 7 business days, you may request assignment.

### Security and Data Privacy

We specialize in secure, cloud-native architectures. **Never** commit real Firebase credentials or API keys. Utilize the provided `.env.example` as a template for your local environment configuration.

### Visual Identity and UI/UX

When contributing to user interfaces, adhere to the **FURO Labs** brand guidelines:

* **Primary Color:** Futuristic Cyan (`#3BE2FF`)
* **Accent Color:** Electric Purple (`#C452FF`)
* **Background:** Dark Navy (`#121E29`)
* **Typography:** 'Space Grotesk' for headlines; clean sans-serif for body text.

---

## Assignment and Coordination

**Get Assigned Before Contributing:**
Please comment on an open issue and wait for a team member to assign it to you before starting work. This prevents duplicate efforts and ensures alignment with our current priorities.

**Unassigned Pull Requests:**
PRs submitted without prior assignment or those that duplicate existing work may be closed or requested for significant revision.

---

**Questions?**
Direct all technical inquiries to the engineering team at [furolabs@gmail.com](mailto:furolabs@gmail.com).
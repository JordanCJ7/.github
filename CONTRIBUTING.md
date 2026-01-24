# ⚡ Welcome to the FURO Labs Ecosystem!

We’re thrilled that you’re interested in contributing to our repositories! At **FURO Labs**, we pride ourselves on pragmatic engineering, senior-led development, and building digital products that scale. Whether you are a core team member, a partner, or an external contributor, this guide ensures our codebase remains clean, secure, and high-performance.

This guide is designed to help you:
- Understand how to contribute effectively to the project.
- Follow best practices for branching, commits, and pull requests.
- Ensure your contributions are reviewed and merged smoothly.

Whether you’re a first-time contributor or a seasoned developer, this document provides clear instructions and helpful references to get started.

> For general project setup, dependencies, and instructions to run the project locally, please check the [README](README.md)

---

## 🌿 Branching and Commit Conventions

To maintain a "senior-led" engineering standard and a conflict-free history, we follow strict conventions.

### 📚 Useful Guides

* [Branch naming best practices](https://gist.github.com/jefffederman/1d492f98b8e3913a75ca)
* [Conventional commits guide](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)

### 🛠 Workflow Rules

* **Separate Branches:** Always create a separate branch for each feature, fix, or documentation change.
* **Naming:** Use prefixes like `feat/`, `fix/`, `docs/`, or `refactor/` (e.g., `feat/ai-integration`).
* **Clean History:** Avoid committing directly to `main`. Commits may be squashed during merge operations to keep the production timeline readable.

---

## 🔀 Opening a Pull Request (**PR**)

* PRs should be opened from `your fork`/`working branch` → the `main` branch of the FURO Labs repository.
* **Focus:** Do not combine multiple unrelated changes. If you have three separate fixes, open three separate PRs.
* **Description:** Provide a concise summary of the change. If the PR relates to an AI feature, mention if `genkit` flows were modified.
* **Reference:** For detailed steps, see the [GitHub Pull Request Guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests).

---

## ✅ Before Submitting Checklist

Ensure your code meets the FURO Labs quality bar:

* [ ] **Runs Locally:** Code runs without errors (`npm run dev`).
* [ ] **TypeScript:** Passes type-checking (`npm run typecheck`).
* [ ] **Linting:** Passes ESLint checks (`npm run lint`).
* [ ] **Formatting:** Code formatted via Prettier (`npm run format` if available).
* [ ] **Security:** No real secrets or Firebase keys are committed (use `.env.local`).
* [ ] **Up to Date:** Branch is synced with the latest `main`.
* [ ] **Assignment:** You have been assigned to the issue you are solving.

---

## 💡 Important Notes

### 👥 Contribution Priority

To ensure quality and maintain our product roadmap, contributions are reviewed in the following order:

1. **Internal Dev Team:** Core FURO Labs engineers and project owners.
2. **Partners & Clients:** Direct stakeholders and authorized collaborators.
3. **External Contributors:** Community members are welcome! If an issue is open and unassigned for more than **3 days**, feel free to request it.

### 🛡 Security & Firebase

We specialize in secure, cloud-native architectures. **Never** commit real Firebase credentials or API keys. Always use the provided `.env.example` as a template for your local environment.

### 🎨 Visual Identity

When contributing to the UI/UX, adhere to our brand guidelines:

* **Primary:** Futuristic Cyan (`#3BE2FF`)
* **Accent:** Electric Purple (`#C452FF`)
* **Background:** Dark Navy (`#121E29`)
* **Font:** 'Space Grotesk' for headlines.

---

### ⚠️ Get Assigned Before Contributing

Please comment on an open issue and wait for a team member to assign it to you before starting work. This prevents duplicate efforts and ensures your time is spent on high-priority tasks.

### 🗂️ Unassigned PRs

PRs submitted without prior assignment or those that duplicate existing work may be closed or requested for heavy revision.

---

### 🚀 Build, scale, and innovate. Let's make something legendary together. 🦊

---

**Questions?** Reach out at [furolabs@gmail.com](mailto:furolabs@gmail.com)
# KartikTyagi-4 — GitHub Profile Setup

This bundle is intended for the special public profile repository:

**https://github.com/KartikTyagi-4/KartikTyagi-4**

## 1. Create the profile repository

1. Sign in to GitHub as `KartikTyagi-4`.
2. Create a **public** repository named exactly `KartikTyagi-4`.
3. Add a `README.md` at the repository root.
4. Upload the contents of this bundle, preserving the folder structure:
   - `README.md`
   - `.github/workflows/snake.yml`
   - `.github/workflows/profile-3d.yml`

If the repository already exists, back up its current README before replacing it.

## 2. Enable GitHub Actions write access

In the profile repository:

1. Open **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions**.
3. Save the setting.

The workflows use the repository-provided `GITHUB_TOKEN`; do not paste a personal access token into the YAML files.

## 3. Run the workflows

1. Open the repository's **Actions** tab.
2. Enable workflows if GitHub asks.
3. Run **Generate contribution snake** using **Run workflow**.
4. Run **Generate 3D contribution graph** using **Run workflow**.
5. Wait for both runs to finish successfully, then refresh your profile.

The snake workflow publishes its SVGs to the `output` branch. The 3D workflow commits SVGs into `profile-3d-contrib/` on the default branch.

## 4. Configure LeetCode

The README currently contains the placeholder `YOUR_LEETCODE_USERNAME`.

1. Find your public LeetCode profile URL.
2. Replace every occurrence of `YOUR_LEETCODE_USERNAME` in `README.md` with the username from that URL.
3. Commit the updated README.

If you do not want to show LeetCode stats yet, remove the entire `./leetcode` section instead of leaving the placeholder.

## 5. Review your project links

The README includes these known project links:

- GaragePro: https://github.com/KartikTyagi-4/GaragePro
- HireSense AI: https://github.com/KartikTyagi-4/HireSense-AI-Powered-Recruitment-Platform
- KARVEX AI: https://karvex-ai-assistant-v8zd.vercel.app/
- Expense Tracker: https://expense-tracker-3ys6.vercel.app/
- TruthShield AI: https://github.com/KartikTyagi-4/TruthShield-AI
- RAGSphere: https://github.com/KartikTyagi-4/RAGSphere

Confirm that the GitHub repositories are public and the live demos still work. Edit any description that no longer matches the current implementation.

## 6. Pin your best repositories

Open your GitHub profile → **Customize your pins**. A suggested order:

1. GaragePro
2. HireSense AI
3. KARVEX AI / its source repository
4. Expense Tracker
5. TruthShield AI
6. RAGSphere

Pin only repositories with a clear README, meaningful commits, and a working project where applicable.

## 7. Optional polish

- Add a professional profile photo.
- Add a concise bio such as: `Final-year CSE student | Java | Full Stack Development | AI/ML`.
- Add your portfolio URL in GitHub profile settings.
- Enable **Include private contributions** in contribution settings only if you are comfortable showing the private-contribution count.
- Keep the profile focused; avoid adding counters or badges that do not add useful information.

## Troubleshooting

- **Snake not visible:** confirm the `output` branch exists after the snake workflow succeeds. The README image URL points to that branch.
- **3D graph not visible:** confirm the 3D workflow succeeded and that `profile-3d-contrib/profile-green-animate.svg` exists on the default branch.
- **Workflow cannot push:** check Settings → Actions → General → Workflow permissions and enable read/write access.
- **Stats cards unavailable:** the public stats/streak/trophy services are third-party services and may have outages or rate limits.
- **LeetCode card blank:** check that the username is correct and that the profile is publicly accessible.

## Files in this bundle

```text
KartikTyagi-GitHub-Profile/
├── README.md
├── SETUP.md
└── .github/
    └── workflows/
        ├── snake.yml
        └── profile-3d.yml
```

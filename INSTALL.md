# Install this profile design in your GitHub repository

Target repository: `Samuel-Lysglu-Santos/Samuel-Lysglu-Santos`

1. Download and extract this package.
2. Open your local clone of `Samuel-Lysglu-Santos/Samuel-Lysglu-Santos` in VS Code.
3. Copy `README.md`, `BRAND.md`, `assets/` and `.github/` from this package into the repository root. Merge folders if they already exist; do not overwrite unrelated files.
4. Review the project descriptions and links in `README.md` before publishing. Replace or remove anything that no longer reflects the current project state.
5. In the VS Code terminal, run:

   ```bash
   git status
   git add README.md BRAND.md assets/profile-header.svg assets/profile-signature.svg .github/workflows/contribution-snake.yml
   git commit -m "Build creative technologist GitHub profile"
   git push origin main
   ```

6. On GitHub, open **Settings → Actions → General** and confirm that workflows are allowed to run. Then open **Actions**, select **Generate contribution snake**, and use **Run workflow** for the first run.
7. When the workflow succeeds, the `output` branch should contain `github-contribution-grid-snake.svg`; the README will load it from that branch.

The profile README is shown automatically when the repository is public, named exactly like the GitHub username, and has a non-empty `README.md` in its root. See: https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme

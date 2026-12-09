# Stage and publish the reproducibility repository

1. **Extract the ZIP.** The extraction root is the repository root and contains `README.md`, `CITATION.cff`, and hidden Git configuration files. Upload the extracted files, not the ZIP. Do not add the original submission archive, raw datasets, local outputs, or notebook checkpoints.
2. **Create an empty private GitHub repository** named `FLT3-ITD-AML-Stromal-Signature`. Do not initialize it with a README, license or `.gitignore`. Use GitHub's usual authentication flow; never place a token or password in a URL, command history, or file.
3. **Stage and inspect the files** from the extracted folder:

   ```bash
   git init -b main
   git add .
   git status --short
   git diff --cached --stat
   git ls-files
   python scripts/check_locked.py
   ```

   Confirm that `.gitignore` and `.gitattributes` are tracked and `data/local/` and `results/local/` are not. Inspect notebooks in a viewer without re-running them, and do not upload replay logs. Check that there is no archive, patient-level table, or editorial material in the staged list.
4. **Push privately.** Replace `YOUR_GITHUB_ACCOUNT` with the actual owner:

   ```bash
   git commit -m "Add BCJ reproducibility package"
   git remote add origin https://github.com/YOUR_GITHUB_ACCOUNT/FLT3-ITD-AML-Stromal-Signature.git
   git push -u origin main
   ```

5. **Before making it public:** Replace the license placeholder with the author-approved license; verify author names and order in `CITATION.cff`; reconcile the figure mapping and references against the final manuscript; review the verification report for analysis-version discrepancies; and obtain permission before adding any withheld files. Decide whether to keep the report inside the public repository. If a restricted file was ever committed, do not publish that history merely because the file was deleted from the current branch.
6. **Verify the URL yourself.** Once cleared, make the repository public if appropriate, open the actual URL in a signed-out browser, and test a clean clone or ZIP download. Re-run `python scripts/check_locked.py` there. Tag a version or record an immutable commit SHA, then replace the provisional wording in the Code Availability statement with the verified repository URL and release identifier. Until then, do not claim public availability.

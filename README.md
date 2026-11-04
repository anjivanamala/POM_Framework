Act as a senior SDET Architect, Security Engineer, and System Designer. Work in this repository and design a secure GPG-based way to manage .json and .properties secrets for our Java, Selenium, and Cucumber framework.

The solution must support:
- Local development on macOS and Windows
- A unique GPG identity and private-key passphrase for each SDET
- Test execution in GitHub Actions
- A chosen master passphrase for recovery
- Secrets that are never committed or printed in plaintext

Start by inspecting the repository. Identify the Java version, build tool, test runner, configuration-loading code, existing .json/.properties files, and GitHub Actions workflows. List sensitive file paths only; never print, quote, or log their contents.

First present a concise, repository-specific design and implementation plan. Explain the key-management model, files to add or change, local setup, CI setup, and how you will verify it. Then wait for my approval before editing files.

Security and architecture requirements:
1. Prefer GPG public-key encryption with one recipient per approved SDET, a dedicated CI identity, and a recovery identity. Each recipient decrypts with their own private key. Use full fingerprints to identify recipients.
2. Treat the master passphrase as protection for an offline recovery private key. Keep that private key and passphrase out of the repository and normal CI workflows. Encrypt files to the recovery public key so authorized maintainers can recover them.
3. Do not silently use one shared symmetric passphrase as the normal team model. If I mean a single shared passphrase instead of a recovery identity, explain the access-control tradeoff and ask me before choosing that design.
4. Keep private keys and passphrases out of source control, command-line arguments, logs, reports, test output, and checked-in scripts. Do not treat Base64 encoding as encryption.
5. For GitHub Actions, use separately stored secrets for the CI private key and its passphrase. Import them into an isolated temporary GPG home with restrictive permissions, clean it up after the job, and expose secrets only to trusted workflows. Never make secrets available to untrusted fork pull requests.
6. Decrypt configuration at runtime and feed plaintext directly to the existing Java configuration loader in memory. Do not write decrypted secrets to the workspace or commit plaintext files. Fail closed if decryption or parsing fails; do not fall back to plaintext configuration.
7. Invoke GPG from Java with ProcessBuilder argument arrays, never through a shell. Do not pass the passphrase in command arguments or environment variables. Use GPG’s agent/pinentry for local use and a non-interactive, standard-input file-descriptor approach for CI. Handle process timeouts, exit codes, and stderr without leaking secrets.
8. Support both macOS and Windows, including GPG executable discovery or an explicit GPG_EXECUTABLE setting. Keep path handling platform-neutral in Java. Document GnuPG installation, key setup, importing keys, encryption, local test execution, and CI configuration for both operating systems.
9. Store encrypted files with a clear suffix such as .json.gpg and .properties.gpg. Add appropriate Git ignore rules for local plaintext config and temporary decrypted files. Keep only sanitized examples in plaintext.
10. Add team member onboarding, offboarding, key revocation, recipient updates, and re-encryption guidance. Explain that removing a recipient later does not make old ciphertext unreadable to someone who already has the old private key.
11. If plaintext secrets are already tracked, report only their paths and recommend rotation and appropriate history remediation. Do not print their contents or rewrite Git history automatically.
12. Avoid logging decrypted values or embedding real secrets in tests. Use dummy data for verification, and follow the repository’s existing Java and test conventions.

After I approve the design, implement it in small, reviewable changes. Update the framework so existing tests load encrypted configuration through one central provider. Add documentation and platform-appropriate helper scripts if useful. Verify with dummy keys and dummy configuration, and report exactly what was verified and any remaining setup I must do in GitHub or on developer machines.

# Publishing

Codex Change Safe v5 uses the new Marketplace identity `jiying2007.codex-change-safe`; it must not reuse the retired `codex-pr-safe` identity.

After the version PR passes `CI Gate` and merges, run **Release v5** manually on `main`. The workflow runs the full Extension Host and GitLab provider matrices, builds the VSIX, and verifies its checksum, SBOM and provenance. Marketplace publication is a separate manual workflow and requires repository secret `VSCE_PAT` with permission to publish the `jiying2007` publisher.

The retired Codex PR Safe Marketplace listing should be marked deprecated and point users to Codex Change Safe.

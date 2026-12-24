# Smart Ward

Private repository for the Smart Ward inpatient workflow application.

## Protected source checkpoint

- Checkpoint: `phase-3-identity-authorization-audit-r1`
- Source archive expected at repository root:
  `smart-ward-phase-3-identity-authorization-audit-r1.zip`
- SHA-256:
  `0cb9909b4104e976ce9a117a65a9991441de066e812a8f201d4ab9c29d9e431d`

The original Phase 3 archive is the protected baseline. Do not replace it with a modified archive. Follow-up changes must use a separate branch and a new checkpoint.

## Add the protected archive

Upload the exact ZIP above to the repository root using GitHub's **Add file → Upload files**. The workflow in `.github/workflows/smart-ward-verify.yml` checks its SHA-256, installs declared dependencies, runs backend/security suites, browser checks, and the mutation harness.

## Release limitations

This repository is for verification and controlled staging only. The supplied project state explicitly says **MVP VERIFIED WITH LIMITATIONS — NOT PRODUCTION-READY**. CLIN-01 remains open pending the clinical owner's decisions. Do not use real patient data or treat a successful CI run as clinical-safety, privacy, regulatory, or production certification.

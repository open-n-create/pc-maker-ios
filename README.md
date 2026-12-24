# pc-maker-ios

GitHub macOS runner probe for building an iOS Unity shell (Unity 2022.3.62f3)
for the PC Maker Legacy Android-to-iOS transplant.

Workflow: `.github/workflows/unity-ios-shell.yml` (manual dispatch, or push to
main touching that file). 35-minute cap.

Required Actions secrets for license activation (add in Settings > Secrets and
variables > Actions): `UNITY_EMAIL`, `UNITY_PASSWORD` (free Unity Personal
account), or `UNITY_LICENSE` (contents of Unity_lic.ulf).

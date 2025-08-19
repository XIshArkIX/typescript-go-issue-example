# Prerequisite

- Installed and enabled `TypeScriptTeam.native-preview` extension

# Information

- Hardware: `Apple M3 Pro`
- OS: `MacOS 14.7.6 (23H626)`
- NodeJS: `v20.18.1`
- npm: `11.4.1`
- `@typescript/native-preview`: `7.0.0-dev.20250818.1`

# Steps to reproduce

1. Open the `.workspace` file
2. Open terminal in any folder under workspace
3. Run `npm i` or `npm ci`
4. Run `npx tsgo --init`

# Expected behavior

Generated `tsconfig.json`

# Actual behavior

Exit code 5 with no logs
# OKG Academy branding package

This directory contains an additive branding layer for the Canvas LMS fork.

## Design goals
- Preserve Canvas LMS application behavior and upstream functionality.
- Use OKG Academy identity for institution-facing branding.
- Prefer Canvas-supported Theme Editor brand variables over invasive application changes.
- Keep custom CSS small, accessible, and easy to review after Canvas upgrades.

## Current palette
- Midnight: #101827
- Deep navy: #17243A
- Blue: #4F8FEF
- Sky: #8FC5FF
- Text: #F4F7FC
- Muted: #A9B7CC
- Surface: #FFFFFF

## Integration plan
1. Deploy Canvas locally or to a supported server.
2. Create the Canvas root account and open its Theme Editor.
3. Apply the logo and brand variables from this package.
4. Test in Canvas beta/test environments before production.
5. Keep the official Canvas navigation, course, assignment, quiz, gradebook, and accessibility behavior intact.

The CSS in this directory is a starting point for a Canvas Theme Editor stylesheet, not a replacement for Canvas stylesheets. Canvas may change its markup between releases, so test after upgrades.

Canvas is licensed under AGPLv3. Review the upstream license and provide corresponding source for network-accessible modified versions as required by the license.

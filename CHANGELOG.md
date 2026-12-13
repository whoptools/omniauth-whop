# Changelog

## 1.0.0 — 2026-12-13

- First stable release, with the same API as 0.1.1. From now on, a breaking
  change comes only in a major version.

## 0.1.1 — 2026-11-15

- Add fresh Rails/Devise integration checks and minimum-dependency CI.
- Cover signing-key rotation, callback paths, and provider failure responses.
- Configure Dependabot and tag-based RubyGems Trusted Publishing.
- Upgrade the local demo's Puma dependency to the patched 7.2 series.
- Verify a real production login and document maintenance/release steps.

## 0.1.0

- Initial Whop OmniAuth strategy with PKCE, state and nonce validation.
- Verified ES256 ID tokens and matching UserInfo subjects.
- Standard OmniAuth user profile and token mapping.
- Sandbox support, Rails/Devise instructions, and a runnable Rack demo.

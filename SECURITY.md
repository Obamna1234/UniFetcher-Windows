# Security

UniFetcher for Windows is now developed in the unified repository
[Obamna1234/UniFetcher](https://github.com/Obamna1234/UniFetcher) (folder `windows/`); see its
`SECURITY.md` and `windows/SECURITY.md` for the full security notes.

## 23 November 2026: AMO API key revoked; Firefox signing removed

The Firefox add-on (AMO) API key was revoked by the owner after the 1 Nov key-backup exposure in the
unified repository, and Firefox extension signing was removed for good: no workflow uses
`AMO_JWT_ISSUER` / `AMO_JWT_SECRET` any more, and the Firefox extension ships unsigned.

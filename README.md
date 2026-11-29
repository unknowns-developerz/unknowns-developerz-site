# Unknowns Developerz

Static studio website for Time Manager and Trading Tycoon. No new third-party dependencies.

- / — studio homepage
- /time-manager/ — product page
- /privacy/ and /support/ — existing Time Manager routes, retained for compatibility
- /trading-tycoon/ — game page
- /trading-tycoon/privacy/ — pre-release privacy policy (review required)
- /trading-tycoon/support/ — support
- /trading-tycoon/delete-account/ — email request route (server cleanup must be implemented and verified)
- /help/ — cross-product directory

Preview locally with python3 -m http.server 8080. Deploy using the existing GitHub Actions workflow on main or via workflow_dispatch. Google verification tag retained.

Before submitting Trading Tycoon to Play Console: confirm production providers, logs, retention and account/server deletion; confirm target audience; add in-app policy and deletion links; verify HTTPS routes and support inbox; replace pre-release notices with reviewed disclosures. The chart is illustrative, not real gameplay. Do not declare backend deletion compliance from the website alone.

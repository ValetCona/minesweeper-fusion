# minesweeper-fusion

Minesweeper + Picross fusion puzzle: fixed, solver-verified no-guess boards
(104 boards, 5x5 to 12x12). Picross run-length hints outside the board,
Minesweeper counts inside, with some information deliberately hidden
("?" hint numbers and "?" pre-opened cells).

- Production: https://web.vcona.net/minesweeper-fusion/
- Dev preview: https://web.vcona.net/minesweeper-fusion-dev/

Single-file static site (`index.html`). Deployed by GitHub Actions via OIDC
to AWS S3 + CloudFront, following the same model as ValetCona/ff14-macro.
The `develop` branch deploys the dev preview; `main` (via pull request)
deploys production.

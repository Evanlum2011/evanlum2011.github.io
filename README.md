# carma-pr-deployments.github.io

Dashboard of the carma PR previews: https://carma-pr-deployments.github.io/

A single static page (`index.html`). It reads the open pull requests of [cismet/carma](https://github.com/cismet/carma), the preview repositories `pr-<number>-<app>` of this organization and the runs of the PR deployment workflow straight from the GitHub API in the browser. There is no build step and no server.

- `404.html`: shown by GitHub Pages for every path without a repository behind it, above all links to a preview whose pull request was closed and whose `pr-<number>-<app>` repository was deleted. It asks the GitHub API once whether the pull request was merged, closed or is still open. Styles come from `/deployment_template/page.css`.
- `fonts/`: Nunito Sans, SIL Open Font License 1.1 (`fonts/OFL.txt`)
- `vendor/qrcode.js`: QR Code Generator by Kazuhiko Arase, MIT license (header of the file)
- `cismet-wordmark-light.svg`, `cismet-wordmark-dark.svg`: also used by the organization profile README in [carma-pr-deployments/.github](https://github.com/carma-pr-deployments/.github)

The table on the organization home page is written by the workflow `pr-preview-overview.yml` in cismet/carma after every preview deploy and cleanup.

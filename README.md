This is an example repo to reproduce an issue with the Oxfmt LSP. The LSP fails to start when the package.json and frontend code are in a subdirectory, rather than the root directory.

To reproduce:
1. Clone this repo
2. Open the repo in VS Code or another editor, with the Oxfmt extension installed
3. Install dependencies with `pnpm install`
4. Open the `index.js` file
5. Observe that the Oxfmt LSP does not start and formatting does not work

# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/general-linear-hypothesis-r/" target="_blank">https://www.kingcopeland.com/general-linear-hypothesis-r/</a>.

## Dev container

With Docker running and the VS Code Dev Containers extension installed, open
this folder in VS Code and run **Dev Containers: Reopen in Container**.
The container uses R 4.6.2 and Quarto 1.8.25. On first creation, `renv`
restores the packages in `renv.lock`. Allow time for compilation before rendering.

- **View HTML** — Right-click `index.html` or another HTML file in the
  Explorer and select **Live Preview: Show Preview**. You can view the
  checked-in tutorial without rendering it first.
- **Use Codex** — Run `codex` in the container terminal and follow the sign-in
  prompts. The Codex extension is also installed in VS Code.
- **Rebuild the tutorial** — Run `sh render.sh` from the repo root. This
  replaces the tracked `index.html`.

To preview in a separate browser, run the following from the repo root
and open [localhost:8000](http://localhost:8000/) using the forwarded port.
Press Ctrl+C to stop the server.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

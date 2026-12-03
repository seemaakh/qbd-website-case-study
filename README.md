# QbD Pharmaceuticals – Company Website

Company and product website for QbD Pharmaceuticals Pvt. Ltd., a pharmaceutical manufacturer in Nepal.

**Live:** https://qbdpharmaceuticals.com

> Client project built by a small team (Sep – Oct 2026). The source code is private; this repository describes how the site is built and released.

## Tech stack
| Part | Technology |
|---|---|
| Application | Laravel (PHP 8.3), Vite |
| Database | MySQL |
| Hosting | Linux shared hosting (cPanel) |

## How a release goes live
```mermaid
flowchart LR
    B[Build release zip] --> U[Upload to server]
    U --> S[setup.sh]
    S --> T[smoke.sh]
    T --> C[cutover.sh]
    C --> L[Live site]
    L -. problem .-> R[rollback.sh]
```
1. **Build:** a release zip is made from committed code only, with production dependencies and built assets. The build fails if a file name's case does not match the code, because the server runs Linux.
2. **setup.sh:** checks the PHP version and environment file, runs database migrations if needed and caches the configuration.
3. **smoke.sh:** starts the new release on a local port and checks key pages before anyone can see it.
4. **cutover.sh:** saves where the live folder points, then switches it to the new release with a symbolic link.
5. **rollback.sh:** points the live folder back to the previous release if something goes wrong.
6. After each deploy, a check confirms pages, redirects, security headers and page speed.

## My part
- Helped develop and deploy the website on Linux hosting
- Used the Bash release scripts for smoke testing, cutover and rollback

## Screenshot
![QbD website](screenshots/home.png)

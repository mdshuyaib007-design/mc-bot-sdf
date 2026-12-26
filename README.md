# SCB Control Center
Single Railway deployment: website dashboard and backend API are served from the same origin. First-run administrator setup is performed in the browser; no manual API request or source edits are required. Read `README_BANGLA.txt` for the short deployment steps.

A Railway Volume mounted at `/data` is required for persistent credentials and profiles. The first-run account is stored as a bcrypt password hash.

This package currently implements the dashboard, authentication, profile creation and persistent settings. It does not yet implement Minecraft bot runtime automation or full browser game streaming. Full Minecraft client streaming needs a separate GUI-capable machine and secure remote desktop service.

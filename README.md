# NYC Department of Sanitation — Graffiti Cleanup Request Form

This repository contains a simple public-facing web form for New York City residents to report graffiti that needs cleanup. The form collects:

- Resident contact information (name, email/phone, home address)
- Graffiti location (address, borough, nearby details, ownership checkbox)
- Graffiti details (surface, approximate size, description)

## Running locally / Previewing

Because this is a single static HTML page, there is nothing to install. You can preview it in two ways:

1. **Open the file directly**: double-click `index.html` (or drag it into a browser window). This is the quickest option.
2. **Run a lightweight local server** (useful if your browser blocks local file requests):
   ```bash
   cd path/to/repo
   python -m http.server 8000
   ```
   Then visit <http://localhost:8000/index.html> in your browser. Stop the server with `Ctrl+C` when you are done.

   If you prefer a one-liner, you can also run the provided helper script from the repo root:
   ```bash
   ./serve.sh
   ```
   It launches the same local server on port 8000 with safe defaults.

The form is fully client-side and shows a confirmation banner on submission.

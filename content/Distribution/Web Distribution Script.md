---
title: Web Distribution Script
description: A reusable build.sh script to package your Love2D game for the web with love.js in one command.
---

Running the [[Distribution/Web|web build steps]] by hand gets repetitive fast. Drop this `build.sh` right inside your project folder to zip your game, compile it with `love.js` in compatibility mode (`-c`), clean up temporary files, and output a ready-to-upload `dist/web/` folder.

## Where the script lives

Put `build.sh` in the root of your Love2D project (it's safe to commit to git — there are no secrets or machine-specific paths in it):

```text
mygame/
├── main.lua
├── build.sh
├── .gitignore     # add dist/ so web builds aren't committed
└── dist/
    └── web/       # created automatically by build.sh
```

> [!NOTE]
> Make sure [love.js](https://github.com/Davidobot/love.js) is installed first (`npm install -g love.js`).

---

## Create `build.sh` (one command)

Run this inside your project folder to create `build.sh` and make it executable:

```bash
cat > build.sh << 'EOF'
#!/usr/bin/env bash
# LÖVE2D Web Build Script — builds this project into dist/web/
set -euo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_NAME="$(basename "$PROJECT_DIR")"
WEB_DIR="$PROJECT_DIR/dist/web"
LOVE_FILE="${PROJECT_NAME}.love"

if ! command -v love.js >/dev/null 2>&1; then
    echo "Error: love.js is not installed. Run: npm install -g love.js"
    exit 1
fi

# Always clean up temp files, even if the build fails
TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

echo "[1/3] Packaging $LOVE_FILE..."
(
    cd "$PROJECT_DIR"
    zip -9 -r "$TMP_DIR/$LOVE_FILE" . -x "*.git*" "*.gitignore" "*.DS_Store" "*.sh" "dist/*" >/dev/null
)

echo "[2/3] Building with love.js..."
(
    cd "$TMP_DIR"
    love.js "$LOVE_FILE" out -c -t "$PROJECT_NAME"
)

echo "[3/3] Copying web files to dist/web/..."
rm -rf "$WEB_DIR"
mkdir -p "$WEB_DIR"
cp -R "$TMP_DIR/out/." "$WEB_DIR/"

echo ""
echo "Done! Web build ready in: dist/web/"
echo "Test locally with: cd dist/web && python3 -m http.server 8000"
EOF
chmod +x build.sh
```

> [!TIP]
> Add `dist/` to your `.gitignore` so compiled `.wasm` and `.data` files don't clutter your git history. The `zip` command already excludes `dist/*` and `*.sh` so they won't end up inside your `.love` file.

---

## Run and test

```bash
./build.sh
cd dist/web
python3 -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

---

## Common tweaks

- **Need more memory?** If the browser console shows an out-of-memory error, add `-m 67108864` (64 MB) to the `love.js` line:
  ```bash
  love.js "$LOVE_FILE" out -c -t "$PROJECT_NAME" -m 67108864
  ```
- **Custom page title:** Change `-t "$PROJECT_NAME"` to `-t "My Game"`.
- **Keep a downloadable `.love` copy:** Add `cp "$TMP_DIR/$LOVE_FILE" "$WEB_DIR/"` right after the `cp -R` line.

---

## Prefer a bare-minimum version?

If you just want a tiny 5-line script with no checks:

```bash
#!/usr/bin/env bash
set -e
rm -rf mygame.love dist/web
zip -9 -r mygame.love . -x "*.git*" "*.gitignore" "*.DS_Store" "*.sh" "dist/*"
love.js mygame.love dist/web -c -t "My Game"
rm -f mygame.love
```

Head back to [[Distribution/Web|Web Distribution]] for embedding and troubleshooting tips.
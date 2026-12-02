<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Browser checks with agent-browser

Use [agent-browser](https://agent-browser.dev/introduction) to drive the running app (e.g. `http://localhost:3000`) when you need to see a change in a real browser.

Setup in a cloud session:

```bash
npm install -g agent-browser
# Reuse the preinstalled Chromium instead of `agent-browser install`;
# the container runs as root, so Chrome's sandbox must be off.
export AGENT_BROWSER_EXECUTABLE_PATH=/opt/pw-browsers/chromium
export AGENT_BROWSER_ARGS=--no-sandbox
```

Typical flow:

```bash
agent-browser open http://localhost:3000
agent-browser snapshot -i          # accessibility tree with refs like @e1
agent-browser click @e2
agent-browser screenshot /tmp/shot.png   # keep screenshots out of the repo
agent-browser close
```

The cloud environment's network policy may block public sites; localhost works.

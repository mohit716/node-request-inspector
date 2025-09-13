# Node Request Inspector

A tiny zero-dependency HTTP server to **inspect requests**. Useful for quick testing of headers, query params, and JSON bodies.

## What it does
- `GET /health` → `ok`
- `GET /time` → `{ "now": "<ISO timestamp>" }`
- `GET /headers` → echoes your request headers as JSON
- `GET /echo?foo=bar` → echoes method, path, query, headers
- `POST /echo` (with JSON or text) → echoes the request back

## Files
```
index.js        # single-file server
(optional) package.json
```

## Run
```bash
node index.js
# Request Inspector → http://localhost:3000
```

## Try it
Open in browser:
- http://localhost:3000/
- http://localhost:3000/health
- http://localhost:3000/time
- http://localhost:3000/headers
- http://localhost:3000/echo?foo=bar

POST JSON:
- **PowerShell**
  ```powershell
  irm http://localhost:3000/echo -Method POST -ContentType "application/json" -Body '{"a":1,"b":"two"}'
  ```
- **curl**
  ```bash
  curl -s -X POST http://localhost:3000/echo -H "Content-Type: application/json" -d '{"a":1,"b":"two"}'
  ```

## package.json
```json
{
  "name": "node-request-inspector",
  "version": "1.0.0",
  "description": "Tiny HTTP echo/time server for testing requests",
  "main": "index.js",
  "scripts": { "start": "node index.js" },
  "license": "MIT"
}
```

## .gitignore 
```
node_modules/
npm-debug.log*
yarn-error.log*
.DS_Store
Thumbs.db
```

## License
MIT

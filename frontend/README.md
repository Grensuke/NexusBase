# NexusBase web client

The React, TypeScript and Vite interface sends a problem to the [discovery API](../backend/src/index.ts) and displays requirements, ranked candidates and solution paths.

## Start the client

Start the [API and local model](../README.md#run-locally) first. In a separate terminal at the repository root, run the following.

```bash
cd frontend
npm ci
npm run dev
```

The [API client](src/api/client.ts) reads `VITE_API_BASE_URL` and defaults to `http://localhost:3000`. Set the origin only in `frontend/.env.local`. The client adds `/api/discover`. Restart Vite after changing this setting.

## Check a discovery request

1. Ask for a tool to convert PDFs to Markdown offline.
2. Inspect the interpreted requirements. Verify that offline operation appears as a constraint.
3. Compare each suggested path with the supporting capabilities. Look for requirements that remain uncovered.
4. If discovery fails, check `/api/health` on the backend and confirm Ollama has the configured model.

Run `npm run lint` for Oxlint and `npm run build` for TypeScript checks and a production build. Use `npm run preview` to inspect the build locally.

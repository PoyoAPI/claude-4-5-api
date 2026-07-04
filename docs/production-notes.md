# Production Notes

- Use Haiku for high-volume low-latency work, Sonnet for balanced coding and planning, and Opus for the hardest reasoning tasks.
- Record model name and usage so routing decisions can be reviewed later.
- Keep system prompts and private product context server-side.
- Use server-side routing for model selection.
- Track latency and usage for each request.
- Set request timeouts and retries around network errors.
- Keep `POYO_API_KEY` on the server.
- Do not log full prompts if they may contain user-private data.

## Security Checklist

- Never expose `POYO_API_KEY` in browser code, mobile apps, screenshots, or public logs.
- Use environment variables or a secret manager for API keys.
- Use allowlisted webhook endpoints when callbacks are enabled.
- Store request metadata separately from sensitive user content when possible.

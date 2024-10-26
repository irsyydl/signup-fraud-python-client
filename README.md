# Synthetic faces at sign-up

Notes while building a Python API client for fintech and marketplace teams.

## Why this page

A blog post series about fake sign-ups, with a detector demo.

## What I did

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from signup_fraud_python_client.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Things I ran into

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Next

- Async client
- Result export to CSV
- Typed response models

## Related

API reference for the hosted FaceSeek search I mention in the docs: https://www.faceseek.online/resources#api

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT

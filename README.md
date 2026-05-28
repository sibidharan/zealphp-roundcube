# zealphp-roundcube

**Roundcube (webmail) on ZealPHP — all 4 modes PASS.**

Roundcube is a popular open-source webmail client. Clean architecture (no top-level function declarations, proper autoloading) means it runs on ZealPHP without any modifications, in every mode.

## Quick start

```bash
docker compose up
# Open http://localhost:9004 for the Roundcube login
```

## Test results

```
Mode 1 (CGI Pool):   200 200 200 200 200  ✅
Mode 3 (Sync+FI):    200 200 200 200 200  ✅ (19ms median)
Mode 4 (Hybrid):     200 200 200 200 200  ✅
Mode 5 (Coroutine):  200 200 200 200 200  ✅
```

10/10 PASS, fastest mode renders in ~19ms.

## License

ZealPHP: MIT. Roundcube: GPLv3.

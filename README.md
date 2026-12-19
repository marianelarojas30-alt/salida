# salida

![salida — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — Outbound guard that **fails closed**: an allow-listed destination does not approve content for it. 34/34 tests, 18 red-team cases pinned. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


The outbound guard. Before content leaves to a destination, it passes here. The point of the
whole tool: a destination being on the allow-list does **not** approve any content for it. Each
sensitive mark (known values, a secret shape like an API key, or line fingerprints of a private
document) must be **explicitly allowed** for that destination; everything else is blocked. In
strict mode (the default) an unknown destination is blocked even when nothing sensitive is
visible, so a secret encrypted in a way no detector knows still cannot leave to an unapproved
place. Node.js only, no dependencies, fails closed.

## Run (download and use)

```bash
# review content before it leaves to a destination
node bin/salida.cjs <file> --destino <url> --config config/ejemplo.json

# read the body from stdin
cat message.txt | node bin/salida.cjs - --destino crm.example.com --config config/ejemplo.json

# offer a decoy to send INSTEAD of blocked content
node bin/salida.cjs <file> --destino <url> --config config/ejemplo.json --senuelo
```

Exit code: `0` = allowed to leave, `2` = **blocked**. Edit `config/ejemplo.json` with your own
marks (what is sensitive) and channels (where it may go and which marks each one allows).

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it decides cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.

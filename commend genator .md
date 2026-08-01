# KaliCG — Kali Command Generator

A browser-based command generator for common penetration testing tools. Fill in a form, get a correctly-flagged command out — no need to memorize syntax for tools you use less often.

**Live demo:** enable GitHub Pages on this repo (Settings → Pages → Deploy from branch `main` / root) and it'll be live at `https://defsohan.github.io/KaliCG/`

## Tools Covered

- **Nmap** — scan type, timing template, port range, NSE scripts, output format
- **SQLmap** — target/data/cookie, level & risk, injection technique, enumeration flags
- **Hydra** — target, service, user/password or wordlists, threads, HTTP-POST-FORM support

## How It Works

Pure HTML/CSS/JS, no backend, no data leaves the browser. Select options, the command builds live in a syntax-highlighted terminal view, click **Copy Command** and run it yourself in your own terminal.

## Why

Inspired by tools like [SQLMapCG](https://acorzo1983.github.io/SQLMapCG/) — built this as a multi-tool version covering the three CLI tools I use most in engagements, so I (and anyone else) can build correct flag combinations faster and with fewer typos during recon and testing.

## Disclaimer

This tool only generates command strings — it does not execute anything or send any traffic. Use generated commands only against systems you are explicitly authorized to test.

---
Built by [Sohan Sardar](https://github.com/defsohan) — Penetration Tester | CEH

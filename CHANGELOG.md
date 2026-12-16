# Changelog

All notable changes to Rust on Rush are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Starter theme rebuilt on Mint-Y-Aqua colors and the Linux Mint site layout,
  with the language color as the accent (Python `#3776ab`, Rust `#dea584`,
  Lua `#000080`, Go `#00add8`).
- Skip link, `aria-current` on the active nav link, visible focus ring,
  automatic dark mode, reduced motion support, `theme-color` meta tag and a
  small screen breakpoint in the scaffold.
- `Permissions-Policy` and `X-Permitted-Cross-Domain-Policies` headers on the
  development server.
- `Host` header validation on the development server: only `localhost`,
  `127.0.0.1` and `::1` are accepted, which blocks DNS rebinding.
- Stricter `Content-Security-Policy` with `manifest-src 'self'`,
  `media-src 'self'` and `worker-src 'none'`.
- Rewritten README and scaffold README with a step by step guide for the
  programmer, a comparison with Ruby on Rails and the security details.

## [1.0.0] - 2026-12-15

First stable release, at feature parity with Python on Trails, Lua on Moonstone
and Go on Cherrygum.

### Added

- `rush init`, `generate page`, `generate collection`, `serve` and `build`,
  with `--version`, `--force`, `--port` and `--base-url`.
- Collections, pagination, tag pages, Atom feeds, drafts, `dynamic_only`,
  languages, locale files and language-suffixed entries.
- Sitemap, `robots.txt`, clean URLs, `404.html`, `.nojekyll` and incremental
  builds that keep unchanged files and remove stale ones.
- Live-reload development server and generated GitHub Pages and GitLab Pages
  pipelines.

### Security

- Strict `Content-Security-Policy` plus `Cross-Origin-Opener-Policy` and
  `Cross-Origin-Resource-Policy` headers on the development server.
- The development server answers methods other than `GET` and `HEAD` with
  `405 Method Not Allowed` and an `Allow` header.
- `build` refuses to write outside `dist/` and skips symlinks in `public/`, so
  exported assets cannot escape the project.
- The fallback 404 page no longer uses inline styles, so it works under the
  strict `style-src 'self'` policy.

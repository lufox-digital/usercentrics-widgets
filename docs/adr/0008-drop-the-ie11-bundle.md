# 8. Drop the Internet Explorer 11 bundle

Date: 2026-12-17

## Status

Accepted

## Context

The build wrote two bundles from the same source: `dist/ucw.js` for current
browsers and `dist/ucw.legacy.js` for Internet Explorer 11.

The legacy bundle did not contain what Internet Explorer 11 needs:

- The `ChildNode.replaceWith` polyfill in `src/replaceWith.js` never reached it.
  `rollup.config.js` listed the file as `external`, and the built file has no
  assignment to `prototype.replaceWith`. Every placeholder is put in place with
  `replaceWith()`.
- The source also uses `Promise` and the `CustomEvent` constructor, which
  Internet Explorer 11 does not have and the build did not polyfill.

This is read from the source and the built file. It was not run in Internet
Explorer 11.

The only plugin used by that bundle alone, `rollup-plugin-polyfill`, accepts
Rollup up to 4.x in its latest release (4.2.0) and so kept the whole build from
moving to Rollup 5.

## Decision

Stop building and publishing `dist/ucw.legacy.js`, and remove
`src/replaceWith.js` and `rollup-plugin-polyfill` with it. This is a breaking
change and ships in a new major version.

## Consequences

A page that includes `ucw.legacy.js` gets no file after the upgrade and has to
include `ucw.js` instead. Markup and configuration stay the same.

Internet Explorer 11 is unsupported. A site that still needs it has to stay on
2.x and bring its own polyfills.

The hold on Babel 7 ([ADR 1](0001-hold-babel-on-7.md)) stands. Its main reason,
the peer range of `@rollup/plugin-babel`, is independent of this bundle.

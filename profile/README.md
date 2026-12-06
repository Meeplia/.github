# Meeplia

Meeplia is a free website for playing classic two-player board games online, in English
and Japanese. It is an independent product, developed and operated under the
**Doraking** brand in Japan.

**Play:** [meeplia.app](https://meeplia.app) · **About, business model and roadmap:**
[meeplia.app/about](https://meeplia.app/about) · **News:** [@Meeplia on X](https://x.com/Meeplia)
· **Contact:** support@meeplia.app

## What you can play today

Twelve games, each with a beginner's guide: Reversi, Shogi, Chess, Go (9×9, 13×13,
19×19), Gomoku, Four in a Row, Checkers, Backgammon, Mancala, Hex, Dots and Boxes and
Nine Men's Morris.

- Play the computer at three strengths, find an online opponent, or invite a friend with
  a private link.
- Every move is checked on the server by Meeplia's own rules engine for that game.
- Match history, favorites and ratings; light and dark themes; Google sign-in (no
  passwords).

## How it is built

- One TypeScript rules module and one computer player per game, shared by the server,
  the web app and the native mobile apps.
- Web app on Next.js, running on Google Cloud Run (Tokyo); Supabase for PostgreSQL and
  sign-in.
- Native iOS and Android apps (Expo / React Native) with boards for all twelve games are
  built and in testing.
- Unit tests, automated self-play between computer players and browser tests of every
  game run before each release.

## Roadmap

- **Next:** App Store and Google Play release, and ads outside matches on the web and in
  the apps (planned for 2027).
- **Later:** original two-player games designed with AI assistance and approved by
  people, more languages, an optional premium membership (never pay-to-win), tournaments
  and IP collaborations.

The product source code is kept in private repositories. This repository holds the
public organization profile and community standards.

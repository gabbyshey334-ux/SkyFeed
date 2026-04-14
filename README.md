# SkyFeed

SkyFeed is a cross-platform social media app built on the AT Protocol (atproto), giving you an open and decentralized social experience on iOS, Android, and Web.

## Tech Stack

- React Native 0.81 with Expo 54
- TypeScript
- React Navigation
- TanStack Query (React Query)
- Lingui (i18n)

## Getting Started

### Prerequisites

- Node.js >= 20
- Yarn 1.22+
- Expo CLI

### Installation

```bash
yarn install
```

### Running the App

```bash
# Start Expo dev server
yarn start

# Web
yarn web

# Android
yarn android

# iOS
yarn ios
```

### Build

```bash
# Web build
yarn build-web
```

### Testing & Linting

```bash
yarn test       # Run Jest tests
yarn lint       # Run ESLint
yarn typecheck  # TypeScript type checking
```

## Project Structure

```
src/
├── alf/          # Design system (ALF) — themes, atoms, tokens
├── components/   # Shared UI components
├── screens/      # Full-page screen components
├── features/     # Macro-features
├── state/        # Queries, preferences, session, persisted storage
├── lib/          # Utilities, constants, helpers
└── locale/       # i18n configuration and language files
```

## AT Protocol

This app connects to the [AT Protocol](https://atproto.com) decentralized social network. Learn more:

- [Overview and Guides](https://atproto.com/guides/overview)
- [Protocol Specifications](https://atproto.com/specs/atp)

## License

MIT — see [./LICENSE](./LICENSE) for details.

---

Built by Gabriel Dosunmu

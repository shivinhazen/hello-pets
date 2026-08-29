# Hello Pets — Mobile Client Fork

Personal fork of [`Hello-Pets/hello-pets`](https://github.com/Hello-Pets/hello-pets) used to explore and iterate on a React Native / Expo mobile client.

> This repository is a fork. The upstream project and its original work belong to the Hello Pets project; this copy documents the environment and changes available in this fork.

## Current scope

The application is structured around Expo and React Native with TypeScript, screen-level organization and utility-first styling. The current root flow initializes the Expo splash lifecycle and renders the sign-in experience, with onboarding and reusable UI modules available under `src/`.

## Stack

| Area | Technologies |
| --- | --- |
| Mobile | React Native 0.73, React 18 |
| Platform | Expo 50, Expo Router |
| Language | TypeScript |
| Styling | NativeWind, Tailwind CSS, CVA, tailwind-merge |
| Interaction | React Native Reanimated |

## Structure

```text
App.tsx
src/
├── components/      # Reusable interface components
├── screens/         # Application screens and flows
├── lib/             # Shared utilities
├── styles/          # Global styling
├── assets/          # Application assets
└── @types/          # Project type declarations
```

## Run locally

```bash
git clone https://github.com/shivinhazen/hello-pets.git
cd hello-pets
yarn install
yarn start
```

Expo can also target a specific platform:

```bash
yarn android
yarn ios
yarn web
```

## Upstream

Original repository: https://github.com/Hello-Pets/hello-pets

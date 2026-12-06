# frontend-toolkit

**Frontend-toolkit** is a command-line tool designed to simplify the creation and configuration of frontend applications. With an interactive interface, it allows developers to select the framework, libraries, and UI tools that best fit their needs, streamlining the process of initializing new projects.

## Project status

This is an interactive TypeScript CLI project. The feature list and roadmap below describe its scope; not every roadmap item is implemented. Run from source for development. Registry availability and compatibility with newer Node.js versions have not been verified here.

## Features

- **Framework Selection**: Choose from popular options like ReactJS, NextJS, VueJS, Astro, Nuxt, and Angular.
- **Library Management**: Incorporate essential libraries such as react-router-dom, react-query, zod, dayjs, among others.
- **UI Library Integration**: Select your preferred user interface library, including ShadcnUI, MUI, AntDesign, and Tailwind.
- **TypeScript Support**: Optionally configure your project with full TypeScript support.
- **Automated Dependency Installation**: Generate and execute automatic installation commands for selected dependencies.
- **Easy Customization**: Configure additional options based on the chosen framework and libraries, adapting to your project's specific needs.

## Run from source

The package declares Node.js 18 or newer. Prefer a supported Node.js release, and verify compatibility with the lockfile.

```sh
git clone https://github.com/el-frontend/frontend-toolkit.git
cd frontend-toolkit
npm ci
npm run dev
```

Follow the interactive prompts. The package declares `frontend-cli` as its executable (not `frontend-toolkit`).

## Development checks

```sh
npm run build
npm run lint
```

The package does not currently declare a test script. Automated tests remain a roadmap item.

## Tasks

- [ ]  Research name availability for frontend-cli or frontend-toolkit
  - [ ]  Pending for names
    - [x]  frontend-toolkit
    - [ ]  elfrontend-cli
    - [ ]  elfrontend-toolkit
    - [ ]  elfront
    - [ ]  elfront-cli
- [ ]  Research how to create a CLI
  - [x]  Select command utility
    - [x]  <https://github.com/tj/commander.js>
      - [x]  Can pass parameters
      - [x]  Can add colors
- [ ]  What are the first functionalities we should include
  - [x]  Create app, first choose name
  - [ ]  Next choose framework/library
    - [x]  ReactJS
    - [x]  NextJS
    - [x]  Astro
    - [x]  Vue?
    - [ ]  Nuxt?
    - [ ]  Svelte?
    - [x]  Angular
  - [ ]  Choose libraries for the project
    - [ ]  ReactJS
      - [ ]  Router
  - [ ]  Next choose UI library
    - [ ]  ReactJS | NextJS
      - [ ]  ShadcnUI
      - [ ]  MUI
      - [ ]  AntDesign
      - [ ]  Tailwind
  - [ ]  Depending on the chosen UI framework, allow selecting default views to add
- [ ]  Add prompt validations
- [ ]  How to deploy it on npm
- [ ]  Create README and how to contribute on GitHub
- [ ]  Promote it
- [ ]  Remove nodemon
- [ ]  Add husky and lint stage configurations
- [ ]  Add semantic-release and commitizen
- [ ]  Add tests

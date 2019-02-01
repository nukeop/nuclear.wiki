# Contributing to Nuclear
There are many ways to contribute to the Nuclear project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the [issues list](https://github.com/nukeop/nuclear/issues). Issues labeled `good first issue` are good candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

## Build and Run
If you want to understand how nuclear works or want to debug an issue, you'll want to get the source, build it, and run the tool locally.

### Getting the sources
`git clone https://github.com/nukeop/nuclear.git`
### Prerequisites
- Git
- Node.JS, see `package.json` for appropriate version
- Npm

Install all dependencies using npm while being in your local folder :
`npm install`


### Dev build process
Make sure you're using the latest version of Node and NPM. To develop the project locally, you should only do:
```bash
$ npm install
$ npm run watch
```
This launches webpack. It watches local files for changes and rebuilds the project as needed. The project also has hot reload built in. And in another terminal window:
```bash
$ npm run electron:dev
```
This launches a development version of the program. Tmux is very useful here so you can keep an eye on all running processes.

---
To run production version:

```bash
$ npm run build:dist
$ npm run electron:prod
```
---
To build for current operating system:
```bash
$ npm run build:dist
$ npm run build:electron
$ npm run pack
```

Instead of `pack` you can use `build:all` to build for all operating systems or `build:[system]` to build for a particular system (see package.json).

In case of errors with dbus/mpris, try removing optional dependencies from package.json and node_modules.

## Linting
We use ESLint for linting our sources. See `.eslintrc.js` for used rules.

## Work Branches
Even if you have push rights on the nuclear repository, you should create a personal fork and create feature branches there when you need them. This keeps the main repository clean and your personal workflow cruft out of sight.

## Pull Requests
Please [issue a pull request](https://github.com/nukeop/nuclear/compare) when you feel your feature or fix is ready for merge. 

To enable us to quickly review and accept your pull requests, always create one pull request per issue and link the issue in the pull request. Never merge multiple requests in one unless they have the same root cause. Be sure to follow our Coding Guidelines and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.

To avoid multiple pull requests resolving the same issue, let others know you are working on it by saying so in a comment.

## Suggestions
We're also interested in your feedback for the future of Nuclear. You can submit a suggestion or feature request through the [issue tracker](https://github.com/nukeop/nuclear/issues). To make this process more effective, we're asking that these include more information to help define them more clearly.

## Discussion Etiquette
In order to keep the conversation clear and transparent, please limit discussion to English and keep things on topic with the issue. Be considerate to others and try to be courteous and professional at all times.
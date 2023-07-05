I try to installthe `react-firebaseui` library but met with errors:
```bash
$ npm install react-firebaseui
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR!
npm ERR! While resolving: refract_book@1.0.0
npm ERR! Found: react@18.2.0
npm ERR! node_modules/react
npm ERR!   react@"^18.2.0" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer react@">=15 <=17" from react-firebaseui@6.0.0
npm ERR! node_modules/react-firebaseui
npm ERR!   react-firebaseui@"*" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
```
The suggestions are to use one of the two flags `--force` or `--legacy-peer-dep`.

## npm install --force vs --legacy-peer-dep
The `npm install --force` and `npm install --legacy-peer-deps` commands are used to handle certain situations related to package installation and dependency resolution. Let's discuss the differences between them:

1. `npm install --force`:
   - The `--force` flag is used to forcefully reinstall dependencies, even if they are already installed in the `node_modules` directory.
   - It can be helpful when you want to re-download and reinstall packages to resolve any potential issues or conflicts.
   - This command overwrites the existing packages, so it should be used with caution as it can potentially break your project if not used properly.

2. `npm install --legacy-peer-deps`:
   - The `--legacy-peer-deps` flag is used to enable the legacy behavior of the package manager when it comes to handling peer dependencies.
   - In npm 7 and later versions, the default behavior regarding peer dependencies has changed. By default, npm now throws an error if peer dependencies are not explicitly declared in your project's `package.json` file.
   - Using the `--legacy-peer-deps` flag allows npm to revert to the legacy behavior of installing packages even if their peer dependencies are not met.
   - This flag can be useful in scenarios where you have packages that are not updated to explicitly declare their peer dependencies, or if you encounter compatibility issues with certain packages.

It's important to note that both `--force` and `--legacy-peer-deps` flags should be used with caution and only in specific scenarios where they are necessary. Before resorting to these flags, it's generally recommended to investigate and understand the root cause of any dependency issues you may be experiencing. Consider checking for updated versions, resolving version conflicts, or updating your project's dependencies and configurations as a first step.

Always ensure you have a backup of your project or use a version control system (e.g., Git) to track changes before making any modifications to your project's dependencies.

## Solution
I choose to use `--legacy-peer-deps`:
```bash
$ npm install --legacy-peer-dep react-firebaseui

added 4 packages, removed 11 packages, and audited 862 packages in 39s

88 packages are looking for funding
  run `npm fund` for details

20 moderate severity vulnerabilities

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
```

# Publish NPM package

## Create an account on npmjs.com

To publish a package to [npmjs.com](https://www.npmjs.com/), the default registry for npm, you need an account.

Open [npmjs.com](https://www.npmjs.com/) and click **Sign Up**.

## Log in to npm from the CLI

Log in with the following command:

```sh
npm login
```

This opens a browser to complete authentication, including 2FA if you have it enabled.

To check that the login succeeded, run:

```sh
npm whoami
```

It prints your account name if you are logged in.

## Edit package.json

_package.json_

```json
{
  "name": "@<youraccount>/<yourpacakge>",
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org"
  },
  "homepage": "https://github.com/<your-github-account>/<yourpackage>#readme",
  "bugs": {
    "url": "https://github.com/<your-github-account>/<yourpackage>/issues"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/<your-github-account>/<yourpackage>.git"
  },
  "bin": {
    "mkserve": "./dist/cli.mjs"
  },
  "files": ["dist"]
}
```

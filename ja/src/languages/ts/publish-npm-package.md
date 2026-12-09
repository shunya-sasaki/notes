# Publish NPM package

## Create an account on npmjs.com

npm のデフォルトレジストリである [npmjs.com](https://www.npmjs.com/) にパッケージを公開するには、アカウントが必要です。

[npmjs.com](https://www.npmjs.com/) を開き、**Sign Up** をクリックします。

## Log in to npm from the CLI

以下のコマンドでログインします。

```sh
npm login
```

ブラウザが開き、認証（2FA を有効にしている場合は 2FA を含む）を完了できます。

ログインに成功したか確認するには、以下を実行します。

```sh
npm whoami
```

ログインできていれば、アカウント名が表示されます。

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

# Argument parsers

Argument parsers turn command-line arguments into values your program can use. This guide introduces four libraries for TypeScript on Node.js and helps you choose one for your project.

<!-- toc -->

- [Commander](#commander)
  - [Overview of Commander](#overview-of-commander)
  - [How to install Commander](#how-to-install-commander)
  - [Example of Commander](#example-of-commander)
  - [When to choose Commander](#when-to-choose-commander)
- [Yargs](#yargs)
  - [Overview of Yargs](#overview-of-yargs)
  - [How to install Yargs](#how-to-install-yargs)
  - [Example of Yargs](#example-of-yargs)
  - [When to choose Yargs](#when-to-choose-yargs)
- [Citty](#citty)
  - [Overview of Citty](#overview-of-citty)
  - [How to install Citty](#how-to-install-citty)
  - [Example of Citty](#example-of-citty)
  - [When to choose Citty](#when-to-choose-citty)
- [Clipanion](#clipanion)
  - [Overview of Clipanion](#overview-of-clipanion)
  - [How to install Clipanion](#how-to-install-clipanion)
  - [Example of Clipanion](#example-of-clipanion)
  - [When to choose Clipanion](#when-to-choose-clipanion)
- [Summary](#summary)

<!-- /toc -->

The examples all accept a required name and an optional `--uppercase` flag. Try each example separately, saving its code as `greet.ts`.

For a new example project, use Node.js 24 or later and prepare a project with ES modules and a TypeScript runner:

_npm_:

```sh
npm init -y
npm pkg set type=module
npm install --save-dev typescript tsx @types/node
```

_pnpm_:

```sh
pnpm init
pnpm add --save-dev typescript tsx @types/node
```

For the pnpm setup, set `"type": "module"` in `package.json`. To run the examples with pnpm, use `pnpm exec tsx greet.ts Alice --uppercase` in place of `npx tsx greet.ts Alice --uppercase`.

Examples verified with Node.js 24.21.0, Commander 15.0.0, Yargs 18.1.0, Citty 0.2.2, and Clipanion 4.0.0-rc.4 (a release candidate).

## Commander

### Overview of Commander

[Commander](https://github.com/tj/commander.js) defines arguments, options, and commands through chained methods. It generates help text and reports usage errors, making it a straightforward starting point for a CLI.

### How to install Commander

_npm_:

```sh
npm install commander
```

_pnpm_:

```sh
pnpm add commander
```

Commander includes TypeScript declarations. For automatic inference of argument and option types, it also offers [`@commander-js/extra-typings`](https://github.com/commander-js/extra-typings); the example below uses explicit types to keep installation simple.

### Example of Commander

```ts
import { Command } from "commander";

const program = new Command();

program
  .name("greet")
  .description("Print a greeting")
  .argument("<name>", "Name to greet")
  .option("--uppercase", "Print in uppercase", false)
  .action((name: string, options: { uppercase: boolean }) => {
    const message = `Hello, ${name}!`;
    console.log(options.uppercase ? message.toUpperCase() : message);
  });

program.parse();
```

```sh
npx tsx greet.ts Alice --uppercase
# HELLO, ALICE!
```

### When to choose Commander

Choose Commander for a general-purpose CLI when your team prefers a readable, chained API. Its main trade-off for TypeScript projects is choosing between manual type annotations and an extra package for argument and option inference.

## Yargs

### Overview of Yargs

[Yargs](https://github.com/yargs/yargs) provides a configurable API for arguments, options, and commands. It also supports features such as configuration files, environment variables, and shell completion for CLIs with broader requirements.

### How to install Yargs

_npm_:

```sh
npm install yargs
npm install --save-dev @types/yargs
```

_pnpm_:

```sh
pnpm add yargs
pnpm add --save-dev @types/yargs
```

### Example of Yargs

```ts
import yargs from "yargs";
import { hideBin } from "yargs/helpers";

yargs(hideBin(process.argv))
  .scriptName("greet")
  .command(
    "$0 <name>",
    "Print a greeting",
    (command) =>
      command
        .positional("name", {
          type: "string",
          describe: "Name to greet",
          demandOption: true,
        })
        .option("uppercase", {
          type: "boolean",
          describe: "Print in uppercase",
          default: false,
        }),
    (args) => {
      const message = `Hello, ${args.name}!`;
      console.log(args.uppercase ? message.toUpperCase() : message);
    },
  )
  .strict()
  .help()
  .parseSync();
```

`$0` defines the default command, so users only need to supply the name.

```sh
npx tsx greet.ts Alice --uppercase
# HELLO, ALICE!
```

### When to choose Yargs

Choose Yargs when your CLI needs configurable parsing or conveniences such as environment-variable integration and shell completion. Its broad API gives you flexibility, but also introduces more configuration choices to learn.

## Citty

### Overview of Citty

[Citty](https://github.com/unjs/citty) defines a command with a configuration object containing its metadata, arguments, and handler. Its `defineCommand` helper provides TypeScript inference, and it supports nested subcommands with lazy loading.

### How to install Citty

_npm_:

```sh
npm install citty
```

_pnpm_:

```sh
pnpm add citty
```

Citty includes TypeScript declarations.

### Example of Citty

```ts
import { defineCommand, runMain } from "citty";

const main = defineCommand({
  meta: {
    name: "greet",
    description: "Print a greeting",
  },
  args: {
    name: {
      type: "positional",
      description: "Name to greet",
      required: true,
    },
    uppercase: {
      type: "boolean",
      description: "Print in uppercase",
      default: false,
    },
  },
  run({ args }) {
    const message = `Hello, ${args.name}!`;
    console.log(args.uppercase ? message.toUpperCase() : message);
  },
});

runMain(main);
```

```sh
npx tsx greet.ts Alice --uppercase
# HELLO, ALICE!
```

### When to choose Citty

Choose Citty when your team prefers configuration objects and wants a compact API for scripts or CLIs. For requirements such as loading configuration files, plan to add your own integration around the command definition.

## Clipanion

### Overview of Clipanion

[Clipanion](https://mael.dev/clipanion/docs/) represents commands as classes, with arguments and options declared as typed properties. Each class implements an `execute` method, keeping a command's inputs and behavior together.

### How to install Clipanion

_npm_:

```sh
npm install clipanion
```

_pnpm_:

```sh
pnpm add clipanion
```

Clipanion includes TypeScript declarations.

### Example of Clipanion

```ts
import { Command, Option, runExit } from "clipanion";

class GreetCommand extends Command {
  name = Option.String();
  uppercase = Option.Boolean("--uppercase", false, {
    description: "Print in uppercase",
  });

  async execute() {
    const message = `Hello, ${this.name}!`;
    const output = this.uppercase ? message.toUpperCase() : message;
    this.context.stdout.write(`${output}\n`);
  }
}

runExit(GreetCommand);
```

```sh
npx tsx greet.ts Alice --uppercase
# HELLO, ALICE!
```

### When to choose Clipanion

Choose Clipanion when your team likes classes and wants to organize a CLI into separate, typed command implementations. That structure can help as commands grow, but may feel verbose for a small script.

## Summary

Use these recommendations as a starting point, taking your team's preferred API style and required features into account.

| Library   | Best suited for                                           | Main trade-off                                       |
| --------- | --------------------------------------------------------- | ---------------------------------------------------- |
| Commander | General-purpose CLIs with a chained API                   | Manual annotations or an extra package for inference |
| Yargs     | CLIs needing extensive parsing and configuration features | More API and configuration choices to learn          |
| Citty     | Scripts and CLIs using configuration objects              | Additional integrations may need custom code         |
| Clipanion | CLIs organized into typed command classes                 | More structure for small scripts                     |

Without `--uppercase`, every example prints `Hello, Alice!`.

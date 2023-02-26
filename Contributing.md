If you're interested in joining the community and helping us make a better Fable, there are two ways to go:

- [Contributing with code](#contributing-with-code)
- Improving the builtin packs
  - There's no guide for that since we're still streamlining GUI-based tools to make pack management easier,
    the only way to edit packs right now is to edit the JSON files directly at `/packs`. Here's an [example](https://github.com/fable-community/example) of editing creating manifest.json file.

## Contributing with Code

> We have the [#discussions](https://discord.gg/Nc6MHtmxmh) channel in our discord, where you can
discuss things related to development. We also have the [#help-and-questions](https://discord.gg/H69RVBxeYY) channel, where you can ask any questions you have about contributing

### Installing Deno

Fable is built with [Deno](https://deno.land), it's a replacement for the more widely known NodeJS. Deno offers native dependency management (doesn't require npm or yarn). It comes with its own linter and test runner, and also supports Typescript and JSX out-of-the-box.

If you don't have Deno installed, follow <https://github.com/denoland/deno_install>

Deno uses URLs for dependency management. For example:

```ts
// example.ts

import {
  multiply,
} from "https://x.nest.land/ramda@0.27.0/source/index.js";

console.log(multiply(2, 2));
console.log(multiply(6, 9));

// > deno run example.ts
// ---------------------
// [output]:
// 4
// 54
```

> For more examples of using Deno, <https://deno.land/manual/examples>

### Fork this repo

Clicking the fork button on the top right will clone the repository to your own account. From there you can clone it to your machine.

> Don't know what are we talking about or never worked with git repos before? check the [first-contributions guide](https://github.com/firstcontributions/first-contributions).

### Setup environment

Create a copy of `.env.example` file and rename the copy to `.env`

Even for development, you need to fill in a lot of variables:
`APP_ID`, `PUBLIC_KEY`, `GUILD_ID` and "BOT_TOKEN" are required to run the discord bot. `FAUNA_SECRET` and while this one is not required unless self-hosting, I recommend setting it in case you need to work with something related to the database.  

Go to <https://discord.com/developers/applications>, and create a new application.

![image](https://user-images.githubusercontent.com/52022280/213862477-28da4498-6bdd-4b56-a116-8ad04d177767.png)

- Copy "APPLICATION ID" to "APP_ID"
- Copy "PUBLIC KEY" to "PUBLIC_KEY"

![image](https://user-images.githubusercontent.com/52022280/213862634-65d22a57-e556-4fc8-b8d6-8abf45a532b1.png)

Navigate to "Bot" from the website's sidebar, and find "TOKEN", Copy it to "BOT_TOKEN"

One more last thing you need is a Discord Server ID. You can get that by enabling "Developer Mode" in your Discord client.

It's available in the "Advanced" section of the settings.

![image](https://user-images.githubusercontent.com/52022280/213862953-7108c3c9-bf37-408a-b923-f840fc5c32f1.png)

Then go to your server, and right-click the name, a new button called "Copy ID" will appear in the context menu.

![image](https://user-images.githubusercontent.com/52022280/213863043-57408ed3-a533-4430-9dfd-bd77a0bcf322.png)

"Copy ID" to "GUILD_ID" in `.env`

### Invite the bot to your server

`https://discord.com/api/oauth2/authorize?client_id=APPLICATION_ID&scope=applications.commands`

Replace "APPLICATION_ID" with your own app id that was copied in the previous step. Then navigate to the URL, and invite it to the server that you just copied the ID of.

### Register slash commands

the `update_commands.ts` file contains all the slash commands that Fable has. Every time we make any changes to our slash commands we need to rerun the `update_commands.ts` script.

Since you just created a new bot, it has no slash commands available. Discord does not detect commands automatically, you need to tell Discord what commands users can use.

```bash
deno run --allow-read --allow-env --allow-net update_commands.ts
```

![image](https://user-images.githubusercontent.com/52022280/213863325-79f7a2b5-ea37-41b3-92c9-c948059fdaba.png)

> If the commands don't appear instantly in your server, like the image above, Then make sure that the "APP_ID", "BOT_TOKEN", and "GUILD_ID" are defined correctly in `.env`.

### Running the bot

If you try calling one of the commands above, it will fail because your bot is not running yet, you run the bot you need to call.

```bash
deno run --watch --allow-net --allow-read --allow-env ./src/interactions.ts
```

> or `deno task start` (a shortcut to the same command, set up in `deno.json`)

But this just runs the bot locally on `http://localhost:8000`, **discord can't call your local host.**

You need to either open the port on your router, or the better option run a tunnel service like ngrok.

We personally use <localhost.run>, but it requires you to have SSH installed

```bash
ssh -R 80:localhost:8000 localhost.run
```

When using a localhost.run, your URL will look like this:

![image](https://user-images.githubusercontent.com/52022280/213873782-97665019-a541-44ce-bb9c-e08b7fcd20bb.png)

Copy it, and go back to the discord portal, under your app id, you can see "INTERACTIONS ENDPOINT URL", that is where you need to paste your URL.

![image](https://user-images.githubusercontent.com/52022280/216799865-5344df5c-7c13-4492-a390-ccfcde37adc3.png)

Click "Save Changes", and you are done. your bot should be ready and running. Test it on your server, And if you have any troubles, shot us a message in [discord][discord].

### FaunaDB

1. Sign up for a free account  
  _Sign up at <https://dashboard.fauna.com/accounts/register>._

2. Create a database  
  _Click **[ NEW DATABASE ]**. Select the **Classic** region group._

3. Create an access key  
  Click **[ SECURITY ]** in the left-side navigation menu. Create a new key for your database. replace "FAUNA_SECRET" with the key.

_For a more detailed description of the signup and database creation steps, see the [official quick start](https://docs.fauna.com/fauna/current/learn/quick_start/quick_start)._

You need to run `update_models.ts` anytime you make changes to the functions in `models` directory

```bash
deno run --allow-read --allow-env --allow-net update_models.ts
```

And need to run the following anytime you make changes to the `schema.gql`

```bash
fauna upload-graphql-schema models/schema.gql --secret "$FAUNA_SECRET" --mode replace
```

### What's next?

You can work on your own ideas, create your own features, fix any bugs you found, or find an issue labeled [Good First Issue][good-first-issue][^1] and start contributing to the code.

Push any changes you make to your fork of Fable. And when you're done, you need to open a "Pull Request" in our original repository.

### Pull Requests

When opening a pull request, describe any changes you made as detailed as you
have the patience to do. And any thoughts you have about those changes. And if those
changes introduce new code, please try your best to write tests for it, no pull
requests will be merged if it's not tested well, by testing your code, it will
be merged faster.

> Github should automatically run tests on every new commit you push on your fork.

The core Fable team monitors all pull requests regularly. We try finishing the pull
requests even if they are missing things, but help us by keeping pull requests
consistent by following the guidelines above, and answering any questions left
by us.

[^1]: A _good first issue_ is a term that refers to beginner-friendly
issues/features that can help new people who are unfamiliar with open-source
make their first contributions.

[discord]: https://discord.gg/ceKyEfhyPQ
[good-first-issue]: https://github.com/ker0olos/fable/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22

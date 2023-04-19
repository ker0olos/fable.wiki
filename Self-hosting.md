Self-hosting is really easy and automated entirely by GitHub Actions and Deno Deploy.

> **Warning** You need to make at least one new commit on the fork for your version of Fable to deploy properly  

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/231623746-4996b0da-8ad2-4076-8b05-8ae09f0cd542.png"/>

### Deno Deploy

1. Fork this repo
2. Go to <https://dash.deno.com>
3. Click New Project
4. From "Deploy from GitHub repository" Select your fork of Fable
5. Select the "main" branch then select "GitHub Actions"
6. Add the following env vars

* `APP_ID` is your discord app id (required)
* `PUBLIC_KEY` is your discord app public key (required)
* [`FAUNA_SECRET` is Fauna database auth key](https://github.com/ker0olos/fable/wiki/FaunaDB) (required)
* `GACHA` is a feature flag (`1` means enabled) (required)
* `TRADING` is a feature flag (`1` means enabled) (required)
* `SYNTHESIZE` is a feature flag (`1` means enabled) (required)
* `COMMUNITY_PACKS` is a feature flag (`1` means enabled) (required)

<br clear="right"/>

### GitHub actions

1. Fork this repo
2. Go to https://github.com/[YOUR_USERNAME]/fable/settings/secrets/actions
3. Fill in the following variables

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/231621403-b81909e4-4eef-4ab3-878e-04bd2b11c98c.png"/>

* `APP_ID` is your discord app id (required)
* `BOT_TOKEN` is your discord bot token (required)
* [`FAUNA_SECRET` is Fauna database auth key](https://github.com/ker0olos/fable/wiki/FaunaDB) (required)
* [`DENO_ID` is deno deploy project name](https://dash.deno.com) (required)
* You can safely ignore the rest if you only plan to make changes to your `main` branch the dummy variables are used to run tests on feature branches 

<br clear="right"/>
<br/>

### Last Step

Now go do your discord developers portal and put the deno deploy URL (https://project_name.deno.dev) into the "INTERACTIONS ENDPOINT URL" box.

That's it, Your version of Fable should work once you make any new commits to the "main" branch, so that all the github actions are triggered.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/231624659-148a1e64-9f4d-4ce0-8425-03f7370a4efe.png"/>


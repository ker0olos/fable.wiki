__You don't need to self-host to use Fable on your server.__

> Fable Team does not provide support about self-hosting and WON'T help you set up self-hosted instances, asking for help in the server will only result in you getting muted or banned. 

Self-hosting is automated entirely by GitHub Actions and Deno Deploy.

**Note** Please ignore "deploy.yml" that Deno Deploy creates,  
It won't work, the actual deploy script is called "deno.yml" and you don't need to touch or edit it.  
Just follow the steps below.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/234091199-2520a7e9-d3da-4e81-b978-200dbee853ad.png"/>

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

<br clear="right"/>

### GitHub actions

1. On your fork
2. Go to **Settings** -> **Secrets** -> **Actions**
3. Fill in the following variables

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/231621403-b81909e4-4eef-4ab3-878e-04bd2b11c98c.png"/>

* `APP_ID` is your discord app id (required)
* `BOT_TOKEN` is your discord bot token (required)
* [`FAUNA_SECRET` is Fauna database auth key](https://github.com/ker0olos/fable/wiki/FaunaDB) (required)
* [`DENO_ID` is deno deploy project name](https://dash.deno.com) (required) (e.g. "self-fabled" in the above image)
* Ignore the rest.

<br clear="right"/>
<br/>

### Deploy

**Note** When you are done you need to make at least one new commit on the fork for Fable to deploy properly, you can edit .env.example and add an empty space. 

### Last Step

Now go do your discord developers portal and put the deno deploy URL (https://deno_id.deno.dev) into the "INTERACTIONS ENDPOINT URL" box.

That's it, Your version of Fable should work once you make any new commits to the "main" branch, so that all the github actions are triggered.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/234547114-2b7c8421-2b67-4242-b872-6c56ee88ed35.png"/>

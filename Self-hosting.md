__You don't need to self-host to use Fable on your server.__

Our team does not provide support about self-hosting and won't help you set-up self-hosted instances, asking for help in the discord server will only result in you getting muted.


<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/f7a397a8-1e4a-4be3-bcc2-d8e8a67adf4b.png"/>
<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/9707c68e-e309-4fa4-86c1-5b9e23c9b1e8.png"/>
<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/e62a129b-491e-4c62-8c8c-fbb76f941bba.png"/>

### Deno Deploy

1. Fork this repo
2. Go to <https://dash.deno.com>
3. Click New Project
4. From "Deploy from GitHub repository" Select your fork of Fable
5. Select the "main" branch then select "Build step with github actions"
5. **Ignore the big blue button**
6. Go to setting and add the following env vars

* `APP_ID` is your discord app id (required)
* `PUBLIC_KEY` is your discord app public key (required)

<br clear="right"/>

### GitHub actions

1. On your fork
2. Go to **Settings** -> **Secrets** -> **Actions**
3. Fill in the following variables

<img align="right" width="700" src="https://github.com/ker0olos/fable/assets/52022280/1acf0299-42eb-418a-ab41-b3a6888ddcbf"/>

* `APP_ID` is your discord app id (required)
* `BOT_TOKEN` is your discord bot token (required)

<br clear="right"/>
<br/>

### Deploy
<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/5f7e7499-7cd3-4ace-8cff-f7a4788fc0e0"/>

- Go back to your Github fork
- Navigate to `.github/workflows/deno.yml` click the edit button then scroll down until you find `${{ secrets.DENO_ID }}`
- Replace it with your Deno ID (e.g. "self-fabled" in the first image)
- Click commit to save the changes

<br clear="right"/>
<br/>

### Last Step

- Go do your discord developers portal
- Put the deno deploy URL (https://deno_id.deno.dev) into the "INTERACTIONS ENDPOINT URL" box

That's it, Your instance of Fable should be working.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/234547114-2b7c8421-2b67-4242-b872-6c56ee88ed35.png"/>

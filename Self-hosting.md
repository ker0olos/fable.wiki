__You don't need to self-host to use Fable on your server.__

**Warning**  
[Fable just moved its database recently to Deno Deploy KV which is in closed beta, you will have to be accepted into the beta before you can self-host.](https://dash.deno.com/kv)

Our team does not provide support about self-hosting and won't help you set-up self-hosted instances, asking for help in the discord server will only result in you getting muted.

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

<br clear="right"/>

### GitHub actions

1. On your fork
2. Go to **Settings** -> **Secrets** -> **Actions**
3. Fill in the following variables

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/231621403-b81909e4-4eef-4ab3-878e-04bd2b11c98c.png"/>

* `APP_ID` is your discord app id (required)
* `BOT_TOKEN` is your discord bot token (required)

<br clear="right"/>
<br/>

### Deploy
<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/5f7e7499-7cd3-4ace-8cff-f7a4788fc0e0"/>

- Go back to your Github fork
- Navigate to `.github/workflows/deno.yml` click the edit button then scroll down until you find ` ${{ secrets.DENO_ID }}`
- Replace it with your Deno ID (e.g. "self-fabled" in the above image)
- Click commit to save the changes

<br clear="right"/>
<br/>

### Last Step

Now go do your discord developers portal and put the deno deploy URL (https://deno_id.deno.dev) into the "INTERACTIONS ENDPOINT URL" box.

That's it, Your version of Fable should be working.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/234547114-2b7c8421-2b67-4242-b872-6c56ee88ed35.png"/>

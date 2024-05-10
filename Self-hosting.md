> [!IMPORTANT]  
> _You can invite our [official verfied bot](https://fable.deno.dev/invite) to your server for free._   
> **You don't need to self-host Fable to use it!**  

> [!IMPORTANT]  
> If you want a database full of anime/manage characters.  
> Use `the-anilist-branch` branch instead of `main`

Our team does not provide support about self-hosting and won't help you setup self-hosted instances, asking for help in the discord server will only result in you getting muted.



### MongoDB 

1. Follow any guide online to get a Mongo database online and get the connection URI, the fastest way is through [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) which offers a free tier.  
2. If not using Atlas make sure your database has ReplicaSet enabled.  
3. Get and store your MongoDB connection URI for the next step.  

<img align="right" width="300" src="https://github.com/ker0olos/fable/assets/52022280/355b0edc-2488-4c99-b048-64915dd6a6be"/>
<img align="right" width="300" src="https://github.com/ker0olos/fable/assets/52022280/99e26159-b345-4f39-877d-d65a599e64c9"/>

### Deno Deploy

1. Fork this repo   
2. Go to <https://dash.deno.com>
3. Click New Project
4. Select your fork of Fable
6. Go down to `Entrypoint` and select `src/interactions.ts`
7. Click Deploy Project
8. Wait for it to finish.
9. Click `Add environmental variables` and then add the following:
* `APP_ID` is your discord app id (required)
* `PUBLIC_KEY` is your discord app public key (required)
* `MONGO_URI` a MongoDB connection URI  (required)

<br clear="right"/>

### Last Step

- Go do your discord developers portal
- Put the deno deploy URL (https://deno_id.deno.dev) into the "INTERACTIONS ENDPOINT URL" box
  - replace `deno_id` with your actual id/url from the deno deploy dashboard.

That's it, Your instance of Fable should be working.

<img align="right" width="500" src="https://user-images.githubusercontent.com/52022280/234547114-2b7c8421-2b67-4242-b872-6c56ee88ed35.png"/>

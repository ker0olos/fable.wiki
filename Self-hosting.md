> [!IMPORTANT]  
> **You don't need to self-host to use Fable!**  
> _You can invite our [official bot](https://fable.deno.dev/invite) to your server for free._ 

> [!WARNING]  
> **We switched to MongoDB recently!**  
> Please be aware before updating your running instances  
> `db/_restore_kv_to_mongo.ts` can automate moving your old database to Mongo.


> [!WARNING]  
> **We switched from AniList recently!**  
> Please be aware before updating your running instances  
> Our new animanga database is still private so updating your self-host will break them.
> We are working on a making it public but can take few more weeks.

Our team does not provide support about self-hosting and won't help you setup self-hosted instances, asking for help in the discord server will only result in you getting muted.


<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/f04edee3-cd4e-48cf-8336-acefd65efa0e.png"/>


### MongoDB 

1. Follow any guide online to get a Mongo database online and get the connection URI, the fastest way is through [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) which offers a free tier.
2. Your database must have ReplicaSet enabled. 

### Deno Deploy

1. Fork this repo
2. Go to <https://dash.deno.com>
3. Click New Project
4. From "Deploy from GitHub repository" Select your fork of Fable
5. Select the "main" branch then select "Build step with github actions"
6. **Click "Add Build Step" but then please ignore the big blue button that says edit in github**
7. Go to settings and add the following env vars
* `APP_ID` is your discord app id (required)
* `PUBLIC_KEY` is your discord app public key (required)
* `MONGO_URI` a MongoDB connection uri  (required)
8. Yes, this time, click this blue button that says save.

<br clear="right"/>

### GitHub actions

1. On your fork
2. Go to **Settings** -> **Secrets** -> **Actions**
3. Fill in the following variables

<img align="right" width="700" src="https://github.com/ker0olos/fable/assets/52022280/1acf0299-42eb-418a-ab41-b3a6888ddcbf"/>

* `APP_ID` is your discord app id (required)
* `BOT_TOKEN` is your discord bot token (required)
* `MONGO_URI` your mongodb connection uri again (required)

<br clear="right"/>
<br/>

<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/35648dcf-8236-4753-9a1c-a30d60006f33"/>

4. Go to the "Actions" tab and confirm running workflows


<br clear="right"/>
<br/>

### Deploy
<img align="right" width="400" src="https://github.com/ker0olos/fable/assets/52022280/5f7e7499-7cd3-4ace-8cff-f7a4788fc0e0"/>

- Go back to your Github fork
- Navigate to `.github/workflows/deploy.yml` click the edit button then scroll down until you find `${{ secrets.DENO_ID }}`
- Replace it with your Deno ID (e.g. "self-fabled" in the first image)
- Click commit to save the changes

<br clear="right"/>
<br/>

### Last Step

- Go do your discord developers portal
- Put the deno deploy URL (https://deno_id.deno.dev) into the "INTERACTIONS ENDPOINT URL" box

That's it, Your instance of Fable should be working.

<img align="right" width="700" src="https://user-images.githubusercontent.com/52022280/234547114-2b7c8421-2b67-4242-b872-6c56ee88ed35.png"/>

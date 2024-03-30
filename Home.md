> [!IMPORTANT]
> **For information related to the gameplay, please call `/help` in discord**  
> This wiki is only about Fable's source code

> We also have the [#help-and-questions](https://discord.gg/H69RVBxeYY) channel, where you can ask any questions you have.


> [!WARNING]  
> **We switched to MongoDB recently!**  
> Please be aware before updating your running instances  
> `db/_restore_kv_to_mongo.ts` can automate moving your old database to Mongo.


> [!WARNING]  
> **We switched from AniList recently!**  
> Please be aware before updating your running instances  
> Our new animanga database is still private so updating your self-host will break them.
> We are working on a making it public but can take few more weeks.

**Useful Links**

- [Status](https://fable.instatus.com)
- [Roadmap](https://github.com/ker0olos/fable/issues/1)
- [Creating your own pack](https://packs.deno.dev)

**Useful Documentations**

- [Self-hosting](https://github.com/ker0olos/fable/wiki/Self-hosting)
- [Installing Deno](https://github.com/ker0olos/fable/wiki/Installing-Deno)

# Getting Involved

If you're interested in joining the community and helping us make a better Fable, there are two ways to go:

- [Dontate (Github)](https://github.com/sponsors/ker0olos)
- [Dontate (Ko-fi)](https://ko-fi.com/ker0olos)
- [Contributing with Code](#contributing-with-code)

## Contributing with Code

<a href='https://codespaces.new/ker0olos/fable?quickstart=1'><img src='https://github.com/codespaces/badge.svg' alt='Open in GitHub Codespaces'></a>

### Getting Setup

> You will need all [Nodejs](https://nodejs.org/en), [Deno](https://github.com/ker0olos/fable/wiki/Installing-Deno) installed.

### Fork this repo

Clicking the fork button on the top right will clone the repository to your own account. From there you can clone it to your machine.

> Don't know what we are talking about or have never worked with git repos before? check the [first-contributions guide](https://github.com/firstcontributions/first-contributions).

### Clone the fork to your local machine 

And also don't forget also to fetch the git submodules

### Setup environment

Run and follow the script instructions 

```sh
deno run -A setup.ts
deno task dev
```

### Stack

- Deno (Runtime)
- Deno Deploy (Production)
- MongoDB (Database)  

We don't use libraries like discord.js or any other

We use Discord Interactions Endpoints (meaning we don't connect to discord using their web sockets server).

This means the code will look unfamiliar to people who are used to developing discord bots using those methods.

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

The Fable team monitors all pull requests regularly. We'll try finishing pull
requests even if they are missing things, but help us by keeping your pull requests
tidy and consistent by following the guidelines above, and answering any questions left
by us.

[^1]: A _good first issue_ is a term that refers to beginner-friendly
issues/features that can help new people who are unfamiliar with open-source
make their first contributions.

[discord]: https://discord.gg/ceKyEfhyPQ
[good-first-issue]: https://github.com/ker0olos/fable/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22


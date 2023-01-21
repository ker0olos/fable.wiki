If you're interested in joining the community and helping us make a better Fable, there are two ways to go:

- ~~Improving the builtin packs~~ (The guide for that is not available yet)
- [Contributing with code](#contributing-with-code)

## Contributing with Code

Fable only uses GitHub.


The core team works here directly. All changes and
plans are public here from the start. You can take _part_ in any of _part_ of
the process.

To contribute, you will need knowledge of Git. if you are not familiar with version management software, [it might be a good idea to go experiment with it on your own first](https://docs.github.com/en/get-started/quickstart) and come back here once you have some basic knowledge of branches and commits.

> We have the [#discussions](https://discord.gg/Nc6MHtmxmh) channel in our discord, where you can
discuss things related to development. We also have the [#help-and-questions](https://discord.gg/H69RVBxeYY) channel, where you can ask any questions you have about contributing.

### Installing Deno

Fable is built with [Deno](https://deno.land), it's a replacement for the more widely known NodeJS. Deno offers native dependency management (doesn't require npm or yarn). It comes with its own linter, test runner, and support typescript out-of-the-box.

We find working with Deno is a much better experience than Node.

If you don't have Deno installed, follow <https://github.com/denoland/deno_install>

Deno uses URLs for dependency management. For example:

```ts
// example.ts

import {
  add,
  multiply,
} from "https://x.nest.land/ramda@0.27.0/source/index.js";

function totalCost(outbound: number, inbound: number, tax: number): number {
  return multiply(add(outbound, inbound), tax);
}

console.log(totalCost(19, 31, 1.2));
console.log(totalCost(45, 27, 1.15));

// > deno run example.ts

// Output
//
// 60
// 82.8
```

> For more examples of using Deno, <https://deno.land/manual/examples>

### Pull Requests

When opening a pull request, describe any changes you made as detailed as you
have the patience to do. And any thoughts you have about those changes. And if those
changes introduce new code, please try your best to write tests for it, no pull
requests will be merged if it's not tested well, by testing your code, it will
be merged faster.

The core Fable team monitors all pull requests regularly. We try finishing the pull
requests even if they are missing things, but help us by keeping pull requests
consistent by following the guidelines above, and answering any questions left
by us.

[^1]: Staring a repo is like voting for a bot on top.gg, and liking a post on
Twitter or Facebook, helps get us a spot on some treading pages.

[^2]: A _good first issue_ is a term that refers to beginner-friendly
issues/features that can help new people who are unfamiliar with open-source
make their first contributions.

[discord]: https://discord.gg/ceKyEfhyPQ
[good-first-issue]: https://github.com/ker0olos/fable/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22

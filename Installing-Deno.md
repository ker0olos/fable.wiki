Fable is built with [Deno](https://deno.land), it's a replacement for the more widely known NodeJS. Deno offers native dependency management (doesn't require npm or yarn). It comes with its own linter and test runner and also supports Typescript and JSX out-of-the-box.

<br/>
<br/>

![image](https://user-images.githubusercontent.com/52022280/232195864-9d2aaa8f-8106-48dd-bde5-41266cae331e.png)

<br/>
<br/>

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

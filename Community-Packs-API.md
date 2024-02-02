**If you want to create your own community pack editor (similar to https://packs.deno.dev) you can use our public API.**

- `/api/user` (`GET`)  
_requires an `authorization` header that is a valid discord access token, from any normal discord app with minimal permissions, only required to verify the user's discord id._  
_retures a pagainated list of all the packs the user (co-)owns with a default limit of 6, sorted by most recently updated_  
_optionally takes the URL queries: `limit` & `offset`_

- `/api/publish` (`POST`)  
_requires an `authorization` header_  
_requires a valid `manifest` object in the body e.g. `{ manifest: Manifest }`_
_publish a new pack (or update an existing pack provided the user (co-)own the pack)_

<!--
- `/api/pack:/packId` (`GET`)  
_returns a single pack manifest_  
_if the pack is private then an `authorization` header is required_
-->

- `/api/popular` (`GET`)  
_returns a list of the most used packs_  
_returned data is pagainated with a default limit of 20_  
_optionally takes the URL queries: `limit` & `offset`_

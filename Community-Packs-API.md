**If you want to create your own community pack editor (similar to https://packs.deno.dev) you can use our public API.**

- `/api/user` (`GET`)  
_requires an `authorization` header that is a valid discord access token, from any normal discord app with minimal permissions, only required to verify the user's discord id._  
_retures a list of all the packs the user (co-)owns_  

- `/api/publish` (`POST`)  
_requires an `authorization` header_  
_requires a valid `manifest` object in the body e.g. `{ manifest: Manifest }`_
_publish a new pack (or update an existing pack provided the user (co-)own the pack)_

- `/api/pack:/packId` (`GET`)  
_returns a single pack manifest_  
_if the pack is private then an `authorization` header is required_
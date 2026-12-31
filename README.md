# Apps for VayuOS

Every app of the store: one directory each, `apps/<package>/`, with the `.wasm` its author signed, what it is, and pictures. Apps come
here by `./vy publish` of the [SDK](https://github.com/vayu26/vy-sdk) -- it makes the pull request for you; nobody needs to do it by hand.

- **New apps** are looked at by a person. **Updates** that ask for no new permission go in by themselves after the checks.
- A package belongs to the key it was first published with. Nobody else can update it.
- A request changes one app's own files (`app.wasm`, `about.json`, `description.txt`, `new.txt`, `1.png` .. `5.png`) and nothing else.
- What the check says of a request is what the store will say: `vy request` in a clone of this repository.
- Handing an app in means agreeing to the [terms](TERMS.md).

Something wrong with an app? Open an issue. Is it harmful? Write to vayuos26@gmail.com, please, and not in public.

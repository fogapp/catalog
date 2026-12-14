# fog-apps

The apps built for [fog](https://github.com/fogapp/fog) that are published
for anyone to run: Stream, Fin and Glass. Every fog reads this catalog out of
the box, and its apps install directly.

Apps built for fog that aren't published yet live in a private catalog
(`beta-catalog`), which a fog reads only if its operator adds it.

This is a `fog-catalog/1` catalog. The format is fog's
`docs/catalog-contract.md`.

```
catalog.yaml          name, what's featured, display order
packs.yaml            the uses fog's setup offers, from this catalog and fog-catalog
apps/<id>/app.yaml    one app: spec, install options, listing, footprint
apps/<id>/tile.svg    its tile
```

## Where the apps are built from

Each entry is built from its own repository (`firstParty: <repo>`). The
clone URL comes from the app store's settings (the cog on the store's
search row; on older fogs, Settings › Preferences › App store), under
First-party app source: a base such as `ssh://git@git.example.com/you/`,
plus `<repo>.git`, or a per-app override. An entry's `publicRepo`, once an
app is published, lets a fog with no base install it too. A fog with
neither leaves the app out of its store.

## Certified

An app that builds from its own repository this way is one built to run on
top of fog, and a fog's store says so: a blue checkmark beside its name, a
place under the **Certified** filter, and a spot in the featured row.
Nothing here asks for it. Fog works it out from `firstParty`, and refuses
an entry that sets `certified` itself.

## Keeping an entry in step with its app

Each app's repository has its own manifest, `<repo>/<id>.fog.yaml`. The
entry here is a copy of its spec, and that copy is what a one-click install
deploys. When the two drift, a store install quietly differs from the app
its author ships. fog's tests check every entry against its manifest field
by field. They run when this repository, `fog-catalog`, and the app
repositories are checked out beside fog (`beta-catalog` too, if present):

```sh
cd ../fog && go test ./internal/catalog
```

Change the manifest and the entry together, then push this repository.
Fogs pick it up at their next fetch.

## License

Copyright (c) 2026 Matthew Werner

The catalog (`catalog.yaml`, each app's `app.yaml`, and this README) is under
the MIT License; see [LICENSE](LICENSE). Copy it, adapt it, and publish
catalogs of your own from it.

The license doesn't cover the apps' tiles and names. Fin, Stream and Glass
are trademarks under [TRADEMARKS.md](TRADEMARKS.md), and each app is under its
own license, which its entry names (`license:`).

Issues are welcome; pull requests aren't accepted for now. See
[CONTRIBUTING.md](CONTRIBUTING.md).

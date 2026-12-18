# Trefle documentation

Source of [docs.trefle.io](https://docs.trefle.io), the guides and API
reference for [Trefle](https://trefle.io). Built with
[Docusaurus 3](https://docusaurus.io/); the reference page renders the OpenAPI
spec in `static/swagger.yaml` with Redoc.

- API source and issues: [treflehq/trefle-api](https://github.com/treflehq/trefle-api)
- Roadmap: [ROADMAP.md](https://github.com/treflehq/trefle-api/blob/master/ROADMAP.md)

## Working on it

```bash
yarn
yarn start   # local server with live reload
yarn build   # static site in build/
```

## The API reference

`static/swagger.yaml` is generated in trefle-api. A workflow there opens a pull
request here whenever the spec changes on its `master`: merge the newest one,
and close the older ones it replaces. Do not edit the file by hand.

## Deployment

Pushing to `master` builds and deploys the site.

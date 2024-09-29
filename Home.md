# Jhipster Generator

Prototyping Backend Engine for WeDAA!

## Install node modules

```
npm install
```

## Link Jhipster Generator

- Create a symbolic Link for the Wedaa Version of Jhipster to global node_modules.

- Use below given commands:

```
npm link
```
```
npm link generator-jhipster
```

- This will link the global symlinked package to the local project's node_modules

## Link Blueprints

- JHipster blueprints are custom templates or extensions that modify or override the default behavior of JHipster generators to tailor application scaffolding to specific needs.

- Clone Wedaa Version blueprints [WeDAA Blueprints](https://github.com/wedaa-tech/jhipster-blueprints)

- Above Cloned repository holds all the blueprints.

- `cd` in to all blueprints one after the other and update and the package.json, Refer blueprint specific `README.md` for more details.

- For linking specific blueprint using below given cmds: 
```
npm link
```
```
npm link generator-jhipster-<blueprint_name>
```

- For more details refer blueprint specific `README.md`
## Troubleshooting and Solutions

#### Problem
### Webpack: TypeError: Cannot read property 'properties' of undefined

#### Solution
Excute below command:
```
npm remove webpack webpack-cli
```
```
npm install --save-dev webpack webpack-cli
```

**Reference** : https://stackoverflow.com/questions/52724312/webpack-typeerror-cannot-read-property-properties-of-undefined

### TypeError: Cannot read properties of undefined (reading 'replace') [ Issue with reading docker version ]

#### Problem

```
file:///${PATH_TO_JHIPSTER_DIR}/generator-jhipster/dist/generators/base-docker/docker-utils.mjs:45
            const dockerVersion = stdout.split(' ')[2].replace(/,/g, '');
TypeError: Cannot read properties of undefined (reading 'replace')
    at file:///${PATH_TO_JHIPSTER_DIR}/generator-jhipster/dist/generators/base-docker/docker-utils.mjs:45:55
```

#### Solution

- Change the docker Version in the following files before linking:

```
cd generators/base-docker
```

- Open docker-utils.mjs, find below given line.
```
const dockerVersion = stdout.split(' ')[2].replace(/,/g, '');
```

- Update with the Docker Version.
```
const dockerVersion = [DockerVersion];
```

- For example:

```
const dockerVersion = "20.10.17";
```
- Now open generator.mjs file.

```
cd generators/docker-compose
```

- Open generator.mjs, find below given line.
```
const composeVersion = stdout.split(' ')[2].replace(/,/g, '');
```

- Update with the Docker Compose Version.
```
const composeVersion = [ComposeVersion];
```

For example:
```
const composeVersion = "1.29.2";
```

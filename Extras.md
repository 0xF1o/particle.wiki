### Build
When your done you can make particle vomit a build into `./dist`
```sh
docker exec -it particle-dev sh -c "npm run build:pl && chown -R $UID /src"
```
from there you can take the html (or twig) files and build something light that does not have infinite depth dependency tree.

### Containerize and run static styleguide
```sh
cat >Dockerfile.static <<EOL
FROM httpd:alpine
COPY ./dist/ /usr/local/apache2/htdocs
EXPOSE 80
EOL
docker build -t particle-static -f Dockerfile.static .
docker run -d -p 10500:80 --name particle-static particle-static
```

### Create zip package
Something you can just drop at netlify or similar
```sh
docker exec -it particle-dev sh -c 'cd /src/dist && zip -r ../dist.zip .'
```

### Crap it onto surge.sh (does not seem to work right now...)
```sh
docker run --rm -it -v "${PWD}/dist:/w" -w /w node:4-slim sh -c 'npm --no-color i -g surge && surge ; cat ~/.netrc'
```
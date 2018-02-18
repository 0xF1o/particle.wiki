## Basics
### Prerequisites
- [git](https://help.github.com/articles/set-up-git/)
- [docker](https://get.docker.com/)

### Find a place to work
maybe in your ~/src directory
```sh
mkdir -p $HOME/src && cd $_
```

### Clone the repository
if you want to commit use your own clone of [phase2/particle](/phase2/particle)
```sh
git clone https://github.com/piccaso/particle.git particle && cd $_
```

### Run setup (once)
This is only required after a clean checkout or if the dependencies change.  
It will take some time...
```sh
docker run --rm -it -v $PWD:/src 0xff/particle bash -c 'npm install && npm run setup'
```

### Start particle/patternlab
This will make your whole project world-writeable and expose a nodejs (eww...) based server on a public port.  
Make sure you understand the implications!
```sh
docker run -d --name particle-dev -v $PWD:/src -p 8080:8080 0xff/particle bash -c 'chmod -R a+rw /src && npm start'
```

### Have a squiz!
You may now navigate to http://localhost:8080

### Build!
something fancy :)  
if your changes are not picked up kill the container: 
```sh
docker rm -f particle-dev
``` 
And restart it (go back 2 steps to: _Start particle..._).  

### Maybe its time to RTFM:
- [phase2 frontend docs](https://phase2.github.io/frontend-docs/)
- [twig templates](https://twig.symfony.com/doc/2.x/templates.html)
- [patternlab docs](http://patternlab.io/docs/)
- [libsass](http://sass-lang.com/guide)

... some of them are really **F**ine
## Extras
### Compile
When your done you can make particle vomit a build into `./dist`
```sh
docker exec -it particle-dev sh -c 'npm run compile:pl'
```
from there you can take the html (or twig) files and build something light that does not have infinite depth dependency tree.

### Containerize and run static styleguide
```sh
docker build -t particle-static -f Dockerfile.static .
docker run -d -p 10500:80 particle-static
```

### Create zip package
Something you can just drop at netlify or similar
```sh
docker exec -it particle-dev sh -c 'cd /src/dist && zip -r ../dist.zip .'
```

### Crap it onto surge.sh (does not seem to work right now...)
```sh
docker run --rm -it -v $PWD/dist:/w -w /w node:4-slim sh -c 'npm --no-color i -g surge && surge ; cat ~/.netrc'
```

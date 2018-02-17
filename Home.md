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
this is only required after a clean checkout or if the dependencies change
```sh
docker run --rm -it -v $PWD:/src 0xff/particle bash -c 'npm install && npm run setup'
```

### Build!
something fancy :)  

### Start particle/patternlab
```sh
docker run --rm -it -v $PWD:/src -p 10080:8080 0xff/particle bash -c 'chmod -R a+rw /src && npm start'
```
Installation for development is more complex than for production (docker). There are numerous dependencies to be installed, with which you can build and test more quickly. 

The main dependencies are:
* __Maven__ Install with: `apt install maven` for linux systems
* __NPM/NodeJS__ Current installation for linux systems: [Here](https://nodejs.org/en/download/package-manager/)
* __Java 8__ (A.k.a version 52)
 
After installation of the main dependencies is finished, you can install the project dependencies:
* __Angular/CLI__ Install with: `npm install -g @angular/cli`

__In project folder:__

* __Angular/JWT__ Install with: `npm install --save @auth0/angular-jwt`
* __RxJS__ Install with: `npm install --save rxjs@6 rxjs-compat@6`
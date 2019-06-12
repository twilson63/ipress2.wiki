# ipress2

Deploying static sites should be simple one command, one pull request, etc. Netlify is the answer to static site deploys.

```sh
npm install netlify-cli -g
netlify login
netlify deploy --dir=dist # deploy to staging verify site
netlify deploy --dir=dist --prod
```

So that is the getting started part, once you have that part completed, then rinse and repeat:

```sh
netlify deploy --dir=dist
netlify deploy --dir=dist --prod
```

If you want to be fancy add some build scripts:

package.json

```json
{
  "scripts": {
     "deploy:staging": "netlify deploy --dir=dist",
     "deploy:prod": "netify deploy --dir=dist --prod"
  }
}
```

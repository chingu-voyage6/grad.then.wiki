Hey!  
Our app depends on `env variables` which we aren't tracking with git.  
In order to run the app please follow the next steps:
1. If you are not familiar with `env variables` and `dotenv` package, please 
go to check:
  - [env variables with dotenv](https://medium.com/@thejasonfile/using-dotenv-package-to-create-environment-variables-33da4ac4ea8f)
  - [dotenv docs](https://github.com/motdotla/dotenv)
  - [env variables in gatsby](https://www.gatsbyjs.org/docs/environment-variables/)
2. Create `.env.development` and `.env.production` files in the root folder of
the app.
3. Add these 2 lines of code in each file
```
CONTENTFUL_ID=token1
CONTENTFUL_TOKEN=token2
```
4. Get current tokens from the active contributors.
5. Run the app.

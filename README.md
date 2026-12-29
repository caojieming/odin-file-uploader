# odin-file-uploader

Basically a stripped down version of Google Drive (or any other personal storage service).

Deployed and live at: 

TODO:
- try to sort out the mess that Prisma 7/8 is causing in my packages
  - AFAIK, some packages (effect, mysql2) have security patches that work with Prisma 8, but I'm using Prisma 7; the only way to fix this is to wait for a Prisma 7 patch
  - for now (workaround), I've added overrides for the packages connected to the Prisma 8 patch
    - every now and then, remove those overrides to check if Prisma 7 has patched itself
- make a homepage (or a temporary page to test/implement things)
- figure out exactly how prisma works
  - create tables for: users
- set up a user sign up + login system
- create a page/form where logged in users can upload a file


## Useful commands/other info

Run `npm i` to install all packages/dev dependencies.<br>
Run `npm outdated` to check if any packages are outdated (can generally ignore yellow packages: current version is the wanted version, but not the latest version).<br>
Run `npm update` to update outdated packages.<br>

Main schema is in `./prisma/schema.prisma`<br>
Connector/adapter (from this local project's prisma to DB) is in `./lib/prisma.js`<br>
Prisma code (to add entries/query the DB) is in `./script.js`<br>

Note: if you want to see the tables synced over to the PostGreSQL DB, you need to prefix the table name with `public.` and use quotes around the table name. For example: `select * from public."Post";`<br><br>


`npx prisma` to view some handy commands + check if installed correctly (optional)<br>

`npx prisma generate` to generate Prisma schema tables + files<br>
`npx prisma migrate dev --name "<migration name>"` to migrate/sync schema tables over to DB (`{migration name}` is like a git commit message, it describes the changes made to the table structure)<br>

`node ./lib/script.js` to run script.js, adding a new user to the DB table and printing all users to terminal<br>
`npx prisma studio` opens a browser visual of DB table<br>


## Extra (personal) notes on deploying servers
1. create new project in Render, and a new DB in Neon
2. populate DB in Neon using Connect -> Node.js -> .env -> plug the link into SERVER_DB_URL in your own .env
- add ""&sslmode=verify-full"" to the end of the link (otherwise the connection will fail)
- make sure populateProdDb.js SQL is correct
- run `npm run popprod`, then check Neon DB tables (terminal execution will keep running for some reason even if the DB has finished populating, just ctr + c out of it)
3. deploy git repo to Render
- build command: `npm install`
- start command: `npm run app server` and add SERVER_DB_URL to Render environmental variables, or `npm run app '{SERVER_DB_URL}'`
- you will need to add a credit card if you removed it before, you can remove it after setting up the project to ensure you don't get charged

## npm scripts included:
`npm run app`<br>
The equivalent of `node --watch app.js`.<br>
Opens an Express server for viewing changes in real time without needing to build.<br>
Default server link: http://localhost:8080/

## Packages included
- express
- ejs
- express-validator
- pg
- express-session
- passport
- passport-local
- bcryptjs
- prisma
  - npm install prisma@prev --save-dev
  - npm install @prisma/client@7 @prisma/adapter-pg pg dotenv
- @quixo3/prisma-session-store
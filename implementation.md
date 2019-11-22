- everything is in a monorepo
- the actual application backend (thing that resolves your projects) and the other actual application (backend that shows you html pages for you to click on and change the actual application backend) are mixed up

## routes

many of the routes are going to change over time, but i see a few staying how they are
 - `/` serves root project
 - `/project` -> dead (no redirect)
 - `/project/*` -> serves your actual project
   - on second thought, maybe we can have `/project/web/*` and `/project/node` etc. instead? probably not
 - `/projects` (lists all of your projects, as in all of them)
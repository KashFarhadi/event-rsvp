# Event RSVP

## Run it

Needs Node.js 20.19 or later (tested with Node 24) and a MongoDB server on `localhost:27017`, for example `docker run --rm -p 127.0.0.1:27017:27017 mongo:7`.

```sh
npm ci
node index.js
```

Then open http://localhost:3000. The guest list is at http://localhost:3000/guests.

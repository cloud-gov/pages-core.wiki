```
module.exports = {
  passport: {
    github: {
      options: {
        clientID: '<<get from github>>',
        clientSecret: '<<get from github>>',
        callbackURL: 'http://localhost:1337/auth/github/callback'
      }
    }
  },
  webhook: {
    endpoint: '<<your ngrok url>>/webhook/github',
    secret: 'test secret'
  }

/* if you're using Postgres you will also need the following */
  ,connections: {
    postgres: {
      adapter: 'sails-postgresql',
      database: 'federalist'
    }
  },
  models: {
    connection: 'postgres'
  }
/**/

};
```

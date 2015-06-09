`module.exports = {`
  `passport: {`
    `github: {`
      `options: {`
        `clientID: '<<get from github>>',`
        `clientSecret: '<<get from github>>'`
      `}`
    `}`
  `},`
  `webhook: {`
    `endpoint: '<<your ngrok host here>>/webhook/github',`
    `secret: 'test secret'`
  `}`
`};`

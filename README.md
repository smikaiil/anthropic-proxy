# anthropic-proxyconst https = require('https');
const http = require('http');

http.createServer((req, res) => {
  const options = {
    hostname: 'api.anthropic.com',
    path: req.url,
    method: req.method,
    headers: {
      ...req.headers,
      host: 'api.anthropic.com'
    }
  };
  const proxy = https.request(options, (r) => {
    res.writeHead(r.statusCode, r.headers);
    r.pipe(res);
  });
  proxy.on('error', (e) => {
    res.writeHead(500);
    res.end(e.message);
  });
  req.pipe(proxy);
}).listen(process.env.PORT || 3000);

{
  "name": "anthropic-proxy",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  }
}

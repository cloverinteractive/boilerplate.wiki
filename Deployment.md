There's multiple ways to deploy your apps depending on your current application setup
worry not for we will cover a couple here in hopes you find any of these convenient for you.

## Deployment via PM2

You can install [PM2](https://github.com/Unitech/pm2) to manage your app, it's got a
simple configuration and you can use it to power multiple apps at the same time and use nginx
to proxy said apps.

### Setting the app

First make sure you got enough rights to install pm2 globally in the server, then:

```sh
npm install pm2 -g
```


You can create config file for all your apps in your home directory:

```javascript
// $HOME/ecosystem.config.js

module.exports = {
  apps: [
    {
      name: 'webapp',
      script: 'build/bundle.js', // this is the server bundle
      cwd: 'webapp',
      instances: 1,
      autorestart: true,
      max_memory_restart: '1G',
      env: {
        NODE_ENV: 'production',
        PORT: 8080,
      }
    }
  ]
};
```

We're going to assume that your web app will live in `$HOME/webapp` so once
you've clone and built or clone and upload into `$HOME/webapp` run:

```sh
pm2 start
```

### Setting up Nginx

We're going to assume you've already installed nginx and you're just missing the configuration
for this app.

```nginx
server {
  listen 80;
  listen [::]:80;

  server_name webapp.com www.webapp.com;

  location / {
    proxy_pass http://localhost:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    prxy_cache_bypass $http_upgrade;
  }
}
```

## Docker

## Github Pages

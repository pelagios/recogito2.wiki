# NGINX Configuration

A few things to take care of when configurating NGINX as a reverse proxy.

1. Extend the file upload limit (default NGINX limit seems to be 1MB)

## Extending the file upload limit 

To set the limit globally, add the line `client_max_body_size 200M;` to the `http` section of the `nginx.conf` file.

To set it for Recogito specifically (recommended), add `client_max_body_size 200M;` to the `server` or `location` part of the site configuration.
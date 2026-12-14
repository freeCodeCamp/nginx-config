# nginx-config

This repository holds the NGINX configuration for the instances that serve our platforms.

- `nginx.conf`: the main file. It loads the other files.
- `sites-enabled/`: one server configuration for each site.
- `conf.d/`: shared configuration files.
- `snippets/`: parts that the site configurations include.
- `maps/`: map files.
- `configs/`, `maintenance/` and `ssl/`: git ignores their contents. Each host writes them: `configs/upstreams.conf`, which `nginx.conf` includes, the maintenance flag files such as `maintenance/API.txt`, and `ssl/dhparam.pem`. Do not delete these directories.

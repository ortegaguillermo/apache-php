# apache-php

A legacy Apache/PHP base image. The Dockerfile in this checkout uses
`php:5.6-apache`; use it only to reproduce older projects, not as the base
for a new deployment.

## Local smoke test

From a checkout of this repository, build the image and create a temporary
document root:

```sh
docker build -t apache-php:local .
smoke_dir=$(mktemp -d)
chmod 755 "$smoke_dir"
mkdir -m 755 "$smoke_dir/public"
printf '%s\n' '<?php echo "apache-php-ok";' > "$smoke_dir/public/index.php"
chmod 644 "$smoke_dir/public/index.php"
docker run --rm -d --name apache-php-smoke -p 127.0.0.1:8080:80 \
  --mount "type=bind,src=$smoke_dir,dst=/var/www/html,readonly" apache-php:local
curl --fail --silent --show-error --retry 5 --retry-connrefused http://127.0.0.1:8080/index.php
docker stop apache-php-smoke
rm "$smoke_dir/public/index.php"
rmdir "$smoke_dir/public" "$smoke_dir"
```

The expected response is `apache-php-ok`. The bundled virtual host serves
`/var/www/html/public`, so a mounted application needs its HTTP entry point
under `public/`. If the build fails while downloading packages, inspect the
first failing step; this image still depends on legacy package sources.

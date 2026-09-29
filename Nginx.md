# Nginx

There is no `.htaccess` on Nginx. You need to reproduce the same deny rules
and route everything else through `index.php`.

> **Deutsch:** [Nginx-DE](Nginx-DE)

## Sample server block

Adjust `server_name`, `root`, and the PHP-FPM socket to your setup. This
assumes the app owns its own vhost (or a top-level location).

```nginx
server {
    listen 80;
    server_name public.example.com;
    root /var/www/timeminator;
    index index.php;

    # Deny sensitive files and directories.
    location = /config.php        { deny all; return 404; }
    location = /config.sample.php { deny all; return 404; }
    location = /VERSION           { deny all; return 404; }
    location ~* \.(sqlite|sqlite-journal|sqlite-wal|sqlite-shm|sql|md)$ {
        deny all;
        return 404;
    }
    location ^~ /data/            { deny all; return 404; }
    location ^~ /schema/          { deny all; return 404; }
    location ^~ /src/             { deny all; return 404; }
    location ^~ /views/           { deny all; return 404; }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;  # adjust to your PHP-FPM
    }
}
```

The exact same rules are in `docs/nginx.conf.sample` inside the release
archive.

## Running in a subfolder

If Timeminator lives under `/timeminator/` on an existing vhost, wrap the
location blocks and prefix each deny path:

```nginx
location ^~ /timeminator/ {
    root /var/www/main-site;   # so that /var/www/main-site/timeminator/ exists
    index index.php;

    location = /timeminator/config.php        { deny all; return 404; }
    location = /timeminator/config.sample.php { deny all; return 404; }
    location = /timeminator/VERSION           { deny all; return 404; }
    location ~* ^/timeminator/.*\.(sqlite|sqlite-journal|sqlite-wal|sqlite-shm|sql|md)$ {
        deny all;
        return 404;
    }
    location ^~ /timeminator/data/            { deny all; return 404; }
    location ^~ /timeminator/schema/          { deny all; return 404; }
    location ^~ /timeminator/src/             { deny all; return 404; }
    location ^~ /timeminator/views/           { deny all; return 404; }

    try_files $uri $uri/ /timeminator/index.php?$query_string;
}

location ~ ^/timeminator/.+\.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
}
```

## HTTPS

Add a matching `listen 443 ssl;` server block with your certificate, and
redirect port 80 → 443. When on HTTPS, set `secure_cookies` to `true` in
`config.php` — see [Security](Security).

## Verify the deny rules

After reload, request these URLs. **None of them may return the file's
contents:**

- `https://example.com/timeminator/config.php`
- `https://example.com/timeminator/data/timeminator.sqlite`
- `https://example.com/timeminator/schema/mysql.sql`
- `https://example.com/timeminator/VERSION`

All must return **404 Not Found**.

See also: [Installation](Installation), [Security](Security).

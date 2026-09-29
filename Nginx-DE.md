# Nginx

Auf Nginx gibt es keine `.htaccess`. Du musst dieselben Deny-Regeln
nachbauen und alles andere durch `index.php` routen.

> **English:** [Nginx](Nginx)

## Beispiel-Server-Block

`server_name`, `root` und den PHP-FPM-Socket an dein Setup anpassen. Der
Block geht davon aus, dass die App einen eigenen vhost (oder eine
Top-Level-Location) hat.

```nginx
server {
    listen 80;
    server_name public.example.com;
    root /var/www/timeminator;
    index index.php;

    # Sensitive Dateien und Verzeichnisse sperren.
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
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;  # an dein PHP-FPM anpassen
    }
}
```

Dieselben Regeln liegen im Release-Archiv unter `docs/nginx.conf.sample`.

## Betrieb in einem Unterordner

Wenn Timeminator unter `/timeminator/` auf einem bestehenden vhost läuft,
Location-Blöcke wrappen und jeden Deny-Pfad präfixen:

```nginx
location ^~ /timeminator/ {
    root /var/www/main-site;   # sodass /var/www/main-site/timeminator/ existiert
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

Einen zweiten Server-Block mit `listen 443 ssl;` und deinem Zertifikat
anlegen, Port 80 → 443 umleiten. Bei HTTPS `secure_cookies` in
`config.php` auf `true` setzen — siehe [Sicherheit](Security-DE).

## Deny-Regeln verifizieren

Nach dem Reload diese URLs aufrufen. **Keine darf den Dateiinhalt
zurückgeben:**

- `https://example.com/timeminator/config.php`
- `https://example.com/timeminator/data/timeminator.sqlite`
- `https://example.com/timeminator/schema/mysql.sql`
- `https://example.com/timeminator/VERSION`

Alle müssen **404 Not Found** liefern.

Siehe auch: [Installation](Installation-DE), [Sicherheit](Security-DE).

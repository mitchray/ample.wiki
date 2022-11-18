```
location /ample {
    if (!-e $request_filename) {
        rewrite ^(.*)$ /ample/index.html;
    }
}
```
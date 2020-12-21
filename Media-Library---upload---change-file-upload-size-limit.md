Error: File too large / “413 Request Entity Too Large” “nginx/version" 

Solution: nginx.conf Add / change client_max_body_size, (default 1M).

Source:
https://www.digitalocean.com/community/questions/request-entity-too-large-when-uploading-image-to-media-library-on-strapi 




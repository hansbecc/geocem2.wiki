#### Changing templates html, css and images

Step 1. Get into de porject GeoCEM.
```bash
   su geonode
```
write the password
```bash
   cd /opt/geonode_custom/geocem/
```

Step 2. Copy the file edited into the container of django4geocem:
For example, to copy the file of CSS style
```bash
   docker cp "geocem/static/css/site_base.css" django4geocem:"/usr/src/geocem/geocem/static/css/"
```
For example, to copy the file of html in templates directory:
```bash
   docker cp "geocem/templates/site_index.html" django4geocem:"/usr/src/geocem/geocem/templates/"
```
For example, to copy an image into static directory:
```bash
   docker cp "geocem/static/img/logo.png" django4geocem:"/usr/src/geocem/geocem/static/img/"
```

Step 2. Just for statics (css, images) files 
Get into the bash
```bash
   docker exec -it django4geocem /bin/bas
```
update statics files in the bash
```bash
   python manage.py collectstatic
```



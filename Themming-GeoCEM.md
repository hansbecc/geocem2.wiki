#### Changing templates html, css and images

**Step 1.** Get into de porject GeoCEM2.
```bash
   su geonode
```
write the password
```bash
   cd /opt/geonode_custom/geocem2/
```
**Step 2.** Create a directory with name snippets:
```bash
   mkdir /opt/geonode_custom/geocem2/src/geocem2/templates/geonode-mapstore-client/snippets
```
inside this directory some templates could be create (the original templates of the geonode are in the directory snippets_geonode_original):  
  - brand_navbar.html
  - hero.html
  - footer.html
  - header.html
  - language_selector.html
  - loader_style.html
  - menu_item.html
  - topbar.html
  - custom_theme.html
  - loader.html
  - menu_item_compact.html
  - search_bar.html

**Step 3.** Create and edit template file, for example, footer.html:
```bash
   {% load static %}
   {% block extra_style %}
   <style>
   .sponsor-fapesp {
   background: url("/static/img/apoio-logo-fapesp.png");
   background-repeat: no-repeat;
   background-position: center;
   background-size: contain;
   text-indent: -9999px;
   height: 60px;
   width: 150px;
   float: left;
   }

   ...

   </style>
   {% endblock %}
   <footer class="gn-footer">

   ...

   </footer>
´´´
   an other example of extended templates
```bash
   {% extends "geonode-mapstore-client/snippets/brand_navbar.html" %}
{% load static %}
{% block extra_style %}
<style>
  .msgapi .gn-hero {
  background-color: var(--gn-jumbotron-bg,#042E6F);
  color: var(--gn-jumbotron-color,#fff);
  }
  .msgapi .gn-menu.gn-primary {
  background-color: var(--gn-primary,#042E6F);
  color: var(--gn-primary-contrast,#fff);
  }
  .msgapi .btn-primary {
  background-color: var(--gn-button-primary-bg,#042E6F);
  border-color: var(--gn-button-primary-border-color,#042E6F);
  color: var(--gn-button-primary-color,#fff);
  }
</style>
{% endblock %}
<!---                                                                                                                                                                                                              
  {% block logo_src %}                                                                                                                                                                                               
  {% static 'img/logo_geocem.png' %}                                                                                                                                                                                 
  {% endblock %}
--->
```

**Step 4.** Create the directory iwth name snippets in the Docker container geocem2:
```bash
   docker exec -it django4geocem /bin/bash
   mkdir geocem2/templates/geonode-mapstore-client/snippets
```

**Step 5.** Copy the file edited into the container of django4geocem2:
For example, to copy the file of html in templates directory:
```bash
   docker cp "src/geocem2/templates/geonode-mapstore-client/snippets/brand_navbar.html" django4geocem2:"/usr/src/geocem2/geocem2/templates/geonode-mapstore-client/snippets/"
```
For example, to copy an image into static directory:
```bash
   docker cp "geocem2/static/img/logo.png" django4geocem2:"/usr/src/geocem2/geocem2/static/img/"
```
Get into the bash
```bash
   docker exec -it django4geocem /bin/bash
```
update statics files in the bash
```bash
   python manage.py collectstatic
```



# OBoard Apps.
### What is "Apps" in OBoard?
If say simple - it's just a site (HTML, CSS, JS) in a **zip** archive. 

Maybe i'll add Python (flask) apps support, but it's kinda hard for ARM phones/tablets to run multiply python scripts.

### How to develop Apps?
As I said earlier, these are just websites, so you will need to write a website in html (you can do it in one file, or three at once with scripts and styles) and then pack it all into a zip archive. After that, you will need an icon (1000x1000) or another square one. 
Make a fork of the oboard-apps repository, in it, create a folder with the name of your application, and put your zip archive there.

Next, open the applist file.json, and add information about your application there. 

It should look something like this:

```json
        {
            "id": "ID",
            "name": "NAME",
            "author": "AUTHOR",
            "zip_url": "https://github.com/yaragirodev/oboard-apps/raw/refs/heads/main/mesh/app.zip",
            "icon_url": "https://github.com/yaragirodev/oboard-apps/blob/main/mesh/icon.png?raw=true",
            "version": "1.0",
            "description": "Московский электронный дневник для Oboard! (на самом деле это просто редирект на сайт)"
        }
```
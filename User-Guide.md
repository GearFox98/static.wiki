# Static :zap: User Guide

## Table of content
[[Installation|User-Guide#installation]]  
[[Starting a new project|User-Guide#starting-a-new-project]]  
[[Using Static :zap:|User-Guide#using-static-zap]]  

## Installation
Static :zap: can be installed via `dpkg` on Debian-like systems using the deb package provided in the [release](https://github.com/GearFox98/static/releases) section.  
Alternatively you can clone the repository and place _static_ where you'd need it. There's no need to copy the whole folder to use the tool, _skel_ folder is the one containing the actual tool. If you'd like to install it, follow the next steps:

| Dependencies |
| ------------ |
| Python 3|

### Debian
For Debian and derivatives, you can use the deb package. Open your terminal and look for the directory you've placed the package, then run
```bash
# dpkg -i static_1.0-1_all.deb
```

### Other Linux
For any other Linux, clone the repository and copy the files to a desired location, for instance `/opt/static` or `/home/user/.local/bin`.  
Issue `chmod +x static-init` in the location you've copied the tool. Lastly, add the program to `PATH` variable.  

## Starting a new project
Assuming you installed Static in your distro, or set the `path` variable to it's location, you can start a new project by issuing `static-init <path>`  
The _path_ argument takes a location to start your new project. This will create a copy of the tool structure into the defined location.

## Using Static :zap:
Static projects have the same structure:  
| Folder | Function |
| ------ | -------- |
| build | Stores the built piece of code from 'pages' |
| dist | Stores the whole site, build and ready to use |
| data | Stores all the media and extra data you'll be using in 'pages' scripts |
| html | Stores two pieces of the HTML, the common info of any page, conveniently the 'header' and the 'footer' of the page |
| pages | Stores all the scripts that will generate the 'changing' part of the pages, each script represents a page |

For the scripts in the root of the project folder:
| Script | Function |
| ------ | -------- |
| static | This manages the actions of the tool, it triggers `check` and `build` commands |
| stutils.py | This is a helper that stores some functions of the tool, it is not necessary to edit it |
| routes.py | This sets some paths of the tool, here you must declare your pages in the ROUTES variable, as well import them for the `build_content` script |

### HTML Pieces
The pieces of code here are separated into two files, one called `header.html` and `footer.html`, this are regular HTML files and are contained in `html` folder. As pointed before, this will be the information repeating at each page. It is allowed to integrate external scripts and styles into the `<head>` tags as long as you place them into the `data` folder or you're getting them from a CDN. Static doesn't really care about HTML stuff as long as the files have the default names.

### Page Blocks
Pages are written as Python modules, it is necessary to keep `__init__.py` in the folder.  
This scripts will return a formatted text, for convenience all pages scripts must have a function called `get()` in order to return this text. Formatting is done via variables. If there's needed to include media stuff, it could be made manually or with the _media()_ function in `stutils.py`. An example is explained below.

```python3
from stutils import media

var = "It works!"

def get():
    return f'''
    <div class="card">
        <h1>{var}</h1>
        <img src={media('static.png')} alt='static' />
        <p>Now it's time to build new stuff!</p>
        <p>Go change the code in pages. Keep it simple and stable!</p>
    </div>
    '''
```

Media values can be stores in variables as well. This will only require to provide the name of the file in media as a parameter. The function will take care of the rest.

### Routing...
As part of the site building, there's needed to tailor each page together, this is done with `routes.py` script. All you have to do is to import your pages, set them in ROUTES variable and call them inside `build()` function.

```python3
from stutils import build_content

# Import each page from 'pages' directory
from pages import (
    index,
    about
)

BUILD_DIR = "build/{0}.html"
HTML = "html/{0}.html"
DATA = "data"

ROUTES = [
    "index",
    "about"
]

# Call build_content with putting the name of the pages (ROUTES) as first argument
# and the second must be the content of the page generated from their respective functions.
def build():
    build_content(
        ROUTES,
        [
            index.get(),
            about.get()
        ]
    )
```

Notice that you must call each page at the same position as set in ROUTES variable.

### Ready. Set. Build!
With all this set, you're ready to build your site!  
Place yourself in the root of your project and call `static build`, this will check the structure, generate the page blocks and tailor them together using the pieces of HTML placed in `html` folder. Once the tool finishes, you can retrieve your site from `dist` folder. Make sure everything is alright before publishing!
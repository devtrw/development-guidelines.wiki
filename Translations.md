# Automatic Page Titles
The application will automatically look for a page title for each module/state in the application by looking up the "pageTitle" translation key for the state.

For eaxample on the biz3.homePage state/module, to define the title set in the page you would define a translation like so:
````json
{
   "biz3": {
      "homePage": {
         "pageTitle": "Biz3 Homepage"
      }
   }
}
````

*Full Translation Key:* biz3.homePage.title
Module: biz3.homePage
Identifier: title


<h1>{{ 'biz3.homePage.title'|transform }}</h1>

<h1>Biz3 Homepage</h1>
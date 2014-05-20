# DsCore usage

## Overview

DsCore is a web based system designed to assist in debugging games built in Psybrus.

While a Psybrus application is running, navigate to http://localhost:1337 in order to access the web interface. The DsCore has two main systems that can be extended: Systems and Functions.

By default, the DsCore web interface will have the following options visible:
* Content - Selecting this will display all currently loaded resources in Psybrus
* Scene - Shows a hierarchy of all entities and resources loaded in the current scene
* Log - Loads the previous 30 items written to the Psybrus log

Inside Scene and Content, links exist to allow you to further delve more in depth into resources.

## Pages

The above Content, Scene and Log pages are examples of pages.

It is possible to add new pages to the DsCore web interface for custom views (for example displaying game statistics). This can be done by one of the following DsCore calls.

```c++
void DsCore::registerPage(std::string regex, std::function < void(DsParameters, BcHtmlNode&, std::string)> fn)
void DsCore::registerPage(std::string regex, std::function < void(DsParameters, BcHtmlNode&, std::string)> fn, std::string display)
```

A registration made with the `display` variable set will cause it to be added to the menu at http://localhost:1337

Adding a page:

```c++
DsCore* core = DsCore->pImpl();
core->registerPage("Stats", &cmdStatistics, "Statistics");
```

**Note:** The first parameter is a regex match, as such parameters can be added to the `registerPage` call. Pages using regex should not use the display variable.

```c++
static void cmdStatistics(DsParameters params, BcHtmlNode& Output, std::string PostContent)
{

}
```

`params` is a map that will contain any regex matches by group name. For example, the DsCore Resource regex is `"Resource/(?<Id>.*)"`. If the user navigates to `http://localhost:1337/Resource/332` then `params["Id"]` would contain `332`.

`PostContent` will contain, if any, post content passed through to the web interface.
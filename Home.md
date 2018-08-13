Seamate is an add-on for [Seahub](https://github.com/haiwen/seahub), the web interface of the file syncing and sharing software [Seafile](https://github.com/haiwen/seafile), that allows the easy modification of Seahub‘s look.

It integrates in the global settings of Seahub and requires no coding knowledge whatsoever. Modifying Seahub to meet your personal / corporate standards is no more than changing a few field values in the familiar Seahub settings.

## Technical implementation
Seamate expands the Branding section in the settings menu in Seahub's admin panel. Seamate writes the customized field values in the Seahub database. Modified HTML templates call these variables every time a Seahub page is loaded.

The implementation approach entails the following consequences:
* ENABLE_SETTINGS_VIA_WEB = True in seahub_settings.py: Unless web settings are enabled, custom changes must be made directly in seahub-settings.py, but Seamate's CSS classes (see below) can be used.
* Seamate integrates on a low level: Changes made in custom HTML or CSS files overwrite changes made in Seamate.
* Seamate can't handle Seafile upgrades, but custom settings can be recovered: When you upgrade Seafile, Seahub loads a fresh set of HTML templates and the changes do not apply any more. Just install Seamate another time following the instructions below to bring back your Seahub custom skin.

Seahub employs several hundred CSS classes. With Seamate, some 35 can be modified right within Seahub. Why "only" this small fraction? Things get unwieldy quickly! We believe -- till proven wrong -- that the set of configurable parameters meets the demand of the large majority of Seamate users. For all other users, more classes would mean more headache. Additionally, all those that wish to take the customization of Seahub even further can still import separate custom HTML/CSS files or make use of the custom CSS in the Seahub settings.

## Use
Open Seahub's admin panel, click on Settings and scroll down to the Branding section.

Seahub-wide (global) settings can be set and individual changes made to Seahub's five central UI elements (login, top bar, navigation sidebar, main, and popups). Whenever possible, colorpickers or dropdown lists are provided for ease of use.

In Seamate's *global settings*, four CSS classes can be manipulated (the class' name in brackets):
* Font                          [GLOBAL\_FONT]
* Border color                  [GLOBAL\_BORDER\_COLOR]
* Border radius                 [GLOBAL\_BORDER\_RADIUS]
* Border thickness              [GLOBAL\_BORDER\_THICKNESS]

For each of Seahub's *five central UI elements*, the following six CSS classes can be modified using colorpickers (the class' name in brackets):
* Background color              [...\_BACKGROUND]
* Text default color            [...\_TEXT]
* Text link color               [...\_LINK]
* Text hover color              [...\_LINK\_HOVER]
* Icon and button color         [...\_ICBU]
* Icon and button hover color   [...\_ICBU_HOVER]

Additionally, the following two elements can be modified in the main element (the class' name in brackets):
* Border color                  [MAIN_TABLE_BORDER_COLOR]
* Border thickness              [MAIN_TABLE_BORDER_THICKNESS]

The custom CSS field in the Branding box can be used to manipulate any other CSS classes not addressed by Seamate. Any specification must be made in [common CSS syntax](https://www.w3schools.com/css/css_syntax.asp).
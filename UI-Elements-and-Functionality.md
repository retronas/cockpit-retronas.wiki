# UI Elements

This document will explain how the elements impact functionality. This should be considered a DRAFT/living document that is subject to change.

All operations are javascript based using `cockpit.js`

## Terms
| term  | description  |
| ------------ | ------------ |
| static | a script that exists at time of retronas installation in `/opt/retronas/scripts/static` |
| dynamic  | a script that is dropped into `/opt/retronas/scripts` as part of an installer |


## Wrappers / Scripts
| script  | privileged | description |
| ------------ | ------------ | ------------ |
| `ansible-runner.sh`  | yes  | execute ansible-playbook based on a keyword match in `/opt/retronas/ansible` |
| `script-runner.sh`   | no* | execute dynamic or static scripts based on name |

*privileges can be escalated with scripts based on system policy etc


## Event Handlers
| class | element  | description  |
| ------------ | ------------ | ------------ |
| `rn-value-updater`  | `button` | Takes a `value` from an associated (by-id) input and passes said `value` as an execution param to `script_runner.sh` |
| `rn-installer`  | `button`  | Takes the element `id` and passes it to `ansible-runner.sh`  |
| `rn-script`  | `button`  | Take the element `id` and passes it to `script-runner.sh`  |
| `rn-menu-item`  | `li` | Takes the element `id` and displays the associated content  |


## Association
Determines a relationship between elements at runtime using `id`-suffix
| event  | element  | value element | id | type |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| `click`  | `button` | `input` | `*-input` | `rn-value-updater`

### Example
1. Page is loaded and an `EventListener` of type `click` is added to respective elements (e.g. button) based on class name
1. User clicks button
1. Function reads the `button` element `id`
1. Function appends `-input` to element `id`
1. Appropriate value is read and passed to the executing function based on the event handler type of the `button` element

## Pagination
`click` type event listeners for pagination are added based on the class `rn-menu-item` at page load. The `click` event will trigger a read of the element `id`, append `-page` to the `id` and (providing the element exists) toggle visibility through the classes `rn-show` and `rn-hidden`


### Example
1. Page Loads
1. Menu item element type `<li>` with `class="rn-menu-item"` with receive an `EventListener` of type `click`
1. User clicks menu item 'Config'
1. `EventListener` will fire function `show_page`
1. `show_page` with read the menu item element `id` of `rn-config`
1. `show_page will replace the class `rn-show` with `rn-hidden` for every element of class `rn-page-container`
1. `show_page` will append `-page` to the element id name
1. `show_page` will replace class `rn-hidden` with `rn-show` 
1. If the page exists, the page is displayed to the user, if not nothing happens, check console for errors.


## Operational Prefix
The operation of some functions can be influenced by appending a prefix to the element `id`
|  prefix | attribute | runner | description |
| ------------ | ------------ | ------------ | ------------ |
| `s-` | `id` |`script_runner.sh` | execute a `static` script in place of default `dynamic` type |

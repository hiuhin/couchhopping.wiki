# Frontend Routes
Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * UserSidebar
  * DirectRequestIndex
  * IndirectRequestIndex
  * CitiesIndex
* `/profile`
  * UserSidebar
  * UserInfo
  * SpotShowPage
  * ReferenceIndex
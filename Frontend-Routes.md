## Frontend Routes

Components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        *  (component)
        * `Footer`

The following routes, defined in App, will render component between NavBar and Footer.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/feeds`
    * `FeedsIndex`
        * `FeedsIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `FeedsIndex`
        * `FeedsIndexItem`
* `/feeds/new`
    * `FeedsForm`
* `/feeds/:feedsId`
    * `FeedsShow`
* `/feeds/:feedsId/edit`
    * `FeedsForm`
* `/sources/:sourceId`
    * `SourceIndex`
        * `Article`
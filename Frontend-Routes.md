# Organizations for Frontend Components



* Root
  * App
     * `NavBar`
     * [ Main Component ]


***

The following routes will be defined in the App Component and will render the components as the `[Main Component]` above. 

# If not logged in:

* `/`
  *`Splash Content`
    * joinForm`

* `/Login`
  *`loginForm`

# Either:

* `/view`
   * `AnimeIndex`
      * `animeIndexItem`
* `/anime/:id`
   * `AnimeDetails`
      * `episodeItem`
* `/episode/:id`
   * `episodeDetails`
   * `comments`

# If logged in:
* `/`
  * redirects to `/Viewall`
* `/watchlist`
  * `AnimeItem`
* `/editProfile`
  * `editForm`

# Modals
* userProfile
* search



   

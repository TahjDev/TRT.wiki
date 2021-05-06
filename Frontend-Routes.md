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
    * `joinForm`
* '/signup
    * `profileForm`

* `/login`
  *`loginForm`

# Either:

* `/view`
   * `AnimeIndex`
      * `animeIndexItem`
* `/service/:id`
   * `Service`
     *  `animeItems`
* `/anime/:id`
   * `AnimeDetails`
      * `episodeItem`
* `/episode/:id`
   * `episodeDetails`
   * `comments`

# If logged in:
* `/`
  * redirects to `/view`
* `/watchlist`
  * `AnimeItem`
* `/editProfile`
  * `editForm`

# Modals
* userProfile
* search



   

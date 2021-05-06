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
    * JoinForm`

* `/Login`
  *`LoginForm`

# Either:

* `/view`
   * `AnimeIndex`
      * `AnimeIndexItem`
* `/anime/:id`
   * `AnimeDetails`
      * `EpisodeItem`
* `/episode/:id`
   * `EpisodeDetails`
   * `Comments`

# If logged in:
* `/`
  redirects to `/Viewall`

# Modals
* UserProfile
* Search



   

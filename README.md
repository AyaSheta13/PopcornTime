<p align="center">
  <img src="app/src/main/res/drawable/my_icon.png" width="120" alt="Popcorn Time logo" />
</p>

<h1 align="center">Popcorn Time</h1>

<p align="center">Find a movie, watch its trailer, and keep it in a list you made yourself.<br/>An Android app built with Kotlin and Jetpack Compose.</p>

| Discover | Playlists | Trailers | Favorites |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/onboarding-discover.png" width="190" alt="Popular and top rated movies" /> | <img src="docs/screenshots/onboarding-playlists.png" width="190" alt="A playlist with two movies" /> | <img src="docs/screenshots/onboarding-trailers.png" width="190" alt="Movie page with a trailer button" /> | <img src="docs/screenshots/onboarding-favorites.png" width="190" alt="Favorite movies grid" /> |

## What you can do

- **Browse** popular, top rated, now playing and upcoming movies, or pick a genre.
- **Search** by name, then filter by category, year and rating.
- **Open a movie** to see its story, cast, rating, similar movies and its YouTube trailer.
- **Save favorites** and build your own playlists. Both stay on the phone.
- **Sign in** with email and password, or skip and look around first.
- **Switch** between dark and light themes, and between English and Arabic movie data.

## More screens

| Welcome | Log in | Create account |
| :---: | :---: | :---: |
| <img src="docs/screenshots/welcome.png" width="190" alt="Welcome" /> | <img src="docs/screenshots/login.png" width="190" alt="Log in" /> | <img src="docs/screenshots/register.png" width="190" alt="Create account" /> |

| My lists | Profile, dark | Profile, light | Menu |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/my-lists.png" width="190" alt="My lists" /> | <img src="docs/screenshots/profile.png" width="190" alt="Profile, dark theme" /> | <img src="docs/screenshots/profile-light.png" width="190" alt="Profile, light theme" /> | <img src="docs/screenshots/menu.png" width="190" alt="Menu" /> |

## Built with

| Part | Tools |
| --- | --- |
| UI | Jetpack Compose, Material 3, Voyager navigation, Coil |
| State | ViewModel, Kotlin Coroutines, StateFlow |
| Movies | TMDB API through Retrofit and OkHttp |
| Saved on the phone | Room |
| Accounts | Firebase Authentication |

```
app/src/main/java/com/example/popcorntime
├── data          Room database, TMDB service, models, repository
├── di            Network setup
├── language      English and Arabic
├── presentation  Compose screens
├── theme         Dark and light
└── viewmodel     Screen state
```

## Run it

You need Android Studio, JDK 17 or newer, and a free [TMDB API key](https://www.themoviedb.org/settings/api).

1. Clone the repository and open it in Android Studio.
2. Add your key to `local.properties`. Git ignores this file, so the key stays on your computer.

   ```properties
   TMDB_API_KEY=your_key_here
   ```

3. Run the app on Android 7.0 (API 24) or newer.

Without a key the app still opens, but the movie lists show an error.

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.

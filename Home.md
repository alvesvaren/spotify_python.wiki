# spotify_python wiki

This project creates an easy-to-use interface for communicating with Spotify on platforms with support for DBus.

### Available features:
- Play tracks from URIs
- Skip to next/previous track
- Play/pause/stop
- See playing state
- Get all dbus metadata from Spotify
- See current track title/artist/album/length/track uri/artwork url

## Docs:

#### `spotify.Spotify:`

> ##### `play():`
> Tells spotify to start playing 

> ##### `play_pause():`
> Tells spotify to toggle playing

> ##### `pause():`
> Tells spotify to pause

> ##### `stop():`
> Tells spotify to stop playing

> ##### `next():`
> Tells spotify to skip to the next song

> ##### `previous():`
> Tells spotify to skip back to the previous song

> ##### `open(uri: str):`
> Plays the specified `uri` in spotify
> 
> `uri` is a spotify track id: `spotify:track:hereisthetrackid` 

> ##### `metadata: dbus.Dictionary`
> Returns the raw dbus metadata

> ##### `track: spotify.Track`
> Returns a track object containing current track data

> ##### `state: str`
> Returns the current playback status as a string
> Example: `"playing"`



#### `spotify.Track:`

> ##### `title: str`
> Track title

> ##### `artist: str`
> Track artist

> ##### `album: str`
> Track album

> ##### `length: float`
> Track length in seconds (rounded to 5 decimals)

> ##### `track_id: str`
> Spotify track id (spotify uri)

> ##### `art_url: str`
> Spotify art url
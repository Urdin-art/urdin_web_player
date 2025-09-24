# Data Model: Urdin Web Player

## Entities

### Song
Represents a single music track.

- **id**: `string` (unique identifier)
- **title**: `string`
- **author**: `string`
- **album**: `string`
- **duration**: `number` (in seconds)
- **mp3_path**: `string`
- **jpg_path**: `string`
- **mp4_path**: `string` (optional)
- **png_path**: `string`
- **vtt_path**: `string` (optional)

### Playlist
A list of songs.

- **name**: `string`
- **songs**: `Array<string>` (list of song IDs)

### Configuration
Defines the application's appearance and behavior.

- **theme_path**: `string`
- **playlist_path**: `string`
- **localstorage_instance**: `string`
- **header_image_path**: `string`
- **header_html**: `string`
- **footer_html**: `string`
- **menu_items**: `Array<Object>`
- **visibility**: `Object`

### Theme
Defines the visual style of the application.

- **colors**: `Object`
- **background_gradient**: `string`
- **border_thickness**: `number`
- **corner_radius**: `number`

### User
Represents a visitor.

- **id**: `string` (unique identifier, e.g., from cookie)
- **preferences**: `Object` (stored in localStorage)
- **stats**: `Object` (stored in the database)

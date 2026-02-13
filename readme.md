# Video Playlist Player

A lightweight, browser-based video player with playlist management for local video files.

## Features

- **Playlist Management**
  - Add multiple videos at once
  - Drag and drop to reorder videos
  - Delete videos from playlist
  - Auto-advance to next video
  - Loops back to beginning when playlist ends

- **Playback Controls**
  - Standard video controls (play, pause, volume, fullscreen)
  - Skip backward 15 seconds (-15 button)
  - Skip forward 60 seconds (+60 button)
  - Horizontal flip for mirrored playback (FLIP button)
  - Time display showing current/total duration

- **Display**
  - "Now Playing" indicator
  - "Up Next" preview
  - Expandable/collapsible playlist view
  - Clean, minimal interface

## How to Use

1. **Open the Player**
   - Open `videoplayer.html` in your web browser

2. **Add Videos**
   - Click "Add Video" button
   - Select one or more video files from your computer
   - Videos will be added to the playlist

3. **Manage Playlist**
   - Click the ▲/▼ button to expand/collapse the playlist
   - Click any video in the list to play it immediately
   - Drag videos to reorder them
   - Click the red ✕ to remove a video

4. **Playback Controls**
   - Use the standard video controls for play/pause/volume
   - Click `-15` to skip back 15 seconds
   - Click `+60` to skip forward 60 seconds
   - Click `FLIP` to horizontally mirror the video

## Technical Notes

- All video processing happens locally in your browser
- No files are uploaded to any server
- Supported video formats depend on your browser (typically MP4, WebM, OGG)
- Playlist data is stored in memory only and will be lost when you close the browser

## Limitations

- **Playlist persistence**: The playlist cannot be saved between sessions due to browser security restrictions that prevent accessing local file paths
- Videos must be re-added each time you open the player
- Maximum video size/length depends on your browser's capabilities

## Browser Compatibility

Works in modern browsers that support:
- HTML5 video element
- FileReader API
- Drag and drop API

Tested in Chrome, Firefox, Edge, and Safari.
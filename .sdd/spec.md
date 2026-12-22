# NaviBee light (fork of Taffyex/NaviBee) - approved by the owner 2026-12-22

## Goal
MusicBee keeps playing local files and shows everything Navidrome knows. Performance first: MusicBee is
already slow; the plugin must add nothing noticeable at startup or on track change.

## Rules
1. Never write audio files. Server ratings are NOT stored into MusicBee (its rating commit rewrites the file).
2. Server data is mostly read. Written to the server, via API only: play + now playing, rating and
   favourite (track/album/artist), play queue. Nothing else (no playlists, tags, bookmarks).
3. Read: play counts, last played, ratings, favourites, play queue, bookmarks from navidrome.db (read-only,
   winsqlite3.dll), refreshed when the database changes on disk; API fallback if the schema differs.
   Biography, similar artists, images, lyrics via API, on demand.
4. MusicBee columns: play count (and last played, to be verified) and Love follow the server.
5. A panel shows every non-empty server field for the current track, album and artist, so new fields appear
   without code changes; favourite albums are listed there.
6. Match local files by real path.
7. Removed: virtual library/storage, streaming, audio and artwork caches, playlists, import.

## Evidence
Probe 2026-12-22, MusicBee 3.6, FLAC and MP3 copies, Library_SetFileTag + Library_CommitTagsToFile, SHA-256
and mtime before/after: PlayCount 7 stored, file unchanged; Rating 4 stored, FILE CHANGED; Love stored,
file unchanged (tested after the rating write). Not yet checked: LastPlayed, persistence across restarts.

### Koel
As mentioned on the [main page](https://github.com/lucidBrot/migrate-from-google-play-music/wiki) of this wiki, I did not manage to install koel on my synology NAS.

### Jellyfin
I did not personally try it, but I received this elaborate email about it from a user of Jellyfin:

> Hey, this may seem out of the blue (because it is) but I was going
> through your repository about converting the CSV files from Google to a
> more sane M3U format, and I saw that in your wiki you had talked about
> looking for alternatives that would run on a NAS (sounds like yours is
> a synology?) but had not found a concrete solution. I wanted to propose
> that you look at Jellyfin (no affiliation to me) as it seems to satisfy
> most if not all of your requirements. Starting with the server, there
> is a docker version (
> https://registry.hub.docker.com/r/jellyfin/jellyfin) which will install
> quickly on your synology NAS (though I run mine in an LXC container
> running debian, it's all the same in the end).


> Auto-Import: If it sees an m3u file in a folder (or sub folder) marked
> as a music library it will pick it up on it's next cycle of the
> metadata which can happens as often as every 15 minutes or be manually
> started by a drop-down menu accessible from the main page. It will scan
> pre-existing files very quickly (using the option to scan for
> new/changed metadata works on my library of 500G of songs in under a
> minute and accomplishes almost anything you want. You can also rescan
> things smaller than a library, for instance just a specific playlist,
> artist, or album) and add them to the library. It prefers to store
> music by artist, however, is fairly flexible in the folder structure if
> it can identify the song with other metadata.
> Auto-remove: It does seem to detect deletions of playlists, but since
> Jellyfin itself relies on the backing XML instead of the m3u (see
> below,) I cannot attest to how this would end if you had a hybrid
> playlist (one populated both with m3u and XML)
> Auto-add: This does
> require a rescan, however as mentioned above, that is not particularly
> cumbersome.
> Sort by date modified: Yes, though it is not default it can sort songs
> (or other media) by date added among other variables like runtime,
> release date, name of {artist,album,song,album artist}, and play count.
> Renaming: It wont rename your files for you, however, if you use a tool
> like picard and allow it to change or move your files, it will not lose
> your metadata assuming the metadata stays constant. For instance, if
> you had song[A] with correct metadata and then renamed the file, it
> will keep all the same stats but may require a re-scan to reassociate
> the file, however if you had song[A] but it had incorrect metadata, you
> could only change the file name and metadata if you re-scanned
> inbetween. This could be accomplished by moving the files>rescan>edit
> metadata (no need to rescan if you edit the metadata inside of
> jellyfin.)
> Write to m3u file apon editing: Unfortunately, to store extra metadata
> jellyfin opts to use XML files with absolute paths instead of an m3u
> file when it comes to saving playlists. This being said, the XML file
> is fairly simple to understand and could easily be converted to an M3U
> if you wanted to move away from jellyfin all together. A sample XML
> file can be found here: https://imagen.click/p/e87d5d25
> Extended m3u: It appears that Jellyfin has some bugs when it comes to
> m3u8 files (see
> https://www.reddit.com/r/jellyfin/comments/ejpu6e/can_jellyfin_use_m3u8_files_or_is_it_purely_m3u/?utm_source=share&utm_medium=web2x&context=3
> ) and sometimes needs to be converted ahead of time, however the
> specific details of this are unclear.
> Auto-remove song: It appears that Jellyfin detects the playlist again
> and does remove the song, but I cant conclusively say weather or not
> the song would always be removed as I dont have enough content in m3u
> format to test.
> Android apps: There is both an official Jellyfin app which works well
> as well as there being many third party apps, of which I prefer Gelli
> (on F-Droid only) as it has a music widget.


> All in all, I think Jellyfin is worth a look for your use-case as it
> would centralize your music, allow you to make backups, and is FOSS,
> which should be a large concern to anyone who uses software.

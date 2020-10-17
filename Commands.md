On this page are all of the commands available on Lasty. The commands are separated into two sections; Last.fm Commands and General Commands. Before each command use the prefix set in `config.json`. For example purposes, the command prefix used in the wiki will be `,`
<br/>
See [Configuration](https://github.com/dxnter/lasty#configuration).

## Last.fm Commands
The character `l` is required before all Last.fm commands.

**Valid Periods**
* week
* month
* 90
* 180
* year
* all

### set
**Usage:** `,l set <lastFMUsername>`

Sets your Last.fm username with Lasty.

### delete
Alternate: **reset**

**Usage:** `,l delete`

Deletes your Last.fm username from Lasty.

### sub
**Usage:** `,l sub`

Subscribes you to the Weekly Recap. A personalized listening report sent to you every week.

### unsub
**Usage:** `,l unsub`

Unsubscribes you from the Weekly Recap. A personalized listening report sent to you every week.

### info
**Usage:** `,l info` or `,l info <lastFMUsername>`

Returns information about a Last.fm profile.

### np
**Usage:** `,np` or `,np <lastFMUsername>`

*Note: Do not use the character `l` before `np`*

Returns the most recently listened track.

### recent
**Usage:** `,l recent` or `,l recent <lastFMUsername>`

Returns the 10 most recently listened to tracks.

### tracks
**Usage:** `,l tracks [period]` or `,l tracks <lastFMUsername> <period>`

*Note: A period is optional and defaulted to `all` when fetching your own listening data. A period is required when a `lastFMUsername` is entered.*

Returns the most listened to tracks for a given time period.

### artists
**Usage:** `,l artists [period]` or `,l artists <lastFMUsername> <period>`

*Note: A period is optional and defaulted to `all` when fetching your own listening data. A period is required when a `lastFMUsername` is entered.*

Returns the most listened to artists for a given time period.

### albums
**Usage:** `,l albums [period]` or `,l albums <lastFMUsername> <period>`

*Note: A period is optional and defaulted to `all` when fetching your own listening data. A period is required when a `lastFMUsername` is entered.*

Returns the most listened to albums for a given time period.

### artist
**Usage:** `,l artist Lil Uzi Vert`

Returns listening data, a biography and similar artists of any given artist.

### topalbums
**Usage:** `,l topalbums Frank Ocean`

Returns the top albums of an artist sorted by popularity.

### toptracks
**Usage:** `,l toptracks Death Grips`

Returns the top albums of an artist sorted by popularity.

### help
**Usage:** `,l help`

Returns the above Last.fm Commands.

## General Commands

### serverinfo
**Usage:** `,serverinfo`

Returns basic information about the Discord server.

### clear
**Usage:** `,clear <numberOfMessages>`

**Administrator Only**: Clears a number of messages from the chat. Valid `numberOfMessages` is 1-100. 

### help
**Usage:** `,help`

Returns the above General Commands.
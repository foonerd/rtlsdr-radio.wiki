# Station Manager

The Station Manager is the plugin's own web page for everything to do with stations: the lists, their names and logos, backups, CSV files, the antenna tools and plugin updates.

## Opening it

- From Volumio: **Plugins > Installed Plugins > FM/DAB Radio > Settings > Radio Station Management**, then *Open in New Tab* or *Open in Current Window*.
- Directly: `http://<player address>:3456` in any browser on your network, for example `http://192.168.1.50:3456` or `http://volumio.local:3456`.

The buttons in the settings use the player's `.local` name. Where such names do not resolve (some routers, some phones, the Volumio app), enter the player's IP address under **Radio Station Management Configuration > Hostname/IP Override**: the address only, without `http://` and without a port.

The page follows Volumio's language setting. It has no login: it is meant for use inside your home network, like the player itself.

## The tabs

| Tab | For |
| --- | --- |
| FM Radio | The FM station list |
| DAB Radio | The DAB station list |
| Recycle Bin | Deleted stations, to restore or remove for good |
| Maintenance | Backups, CSV import and export, station logos, plugin update |
| Antenna Positioning | The [antenna tools](Antenna-Positioning-Tools) |
| Artwork Block List | Phrases that must not start an artwork lookup |

## The station lists

![The FM Radio tab of the Station Manager: counters, search, and one row per station with its logo, name and buttons](images/station-manager-fm.png)

Above each list, cards show the number of stations, of favourites, of hidden stations and of stations without a logo. A press on the **No logo** card shows only those. A search field filters the list as you type.

Each row is one station:

| Element | What it does |
| --- | --- |
| Logo | Shows the station's logo, or an empty frame. A press opens the logo dialog; see [Station Logos](Station-Logos). |
| Name | The name shown in Volumio. Type a name of your own to replace it. |
| Frequency | Under the name of an FM station. |
| Signal | On the station that is playing: its reception level, from 1 to 5. |
| Star | Marks the station as a favourite; favourites are listed under *Favorites* in Volumio. |
| Eye | Hides the station from Volumio's lists without deleting it. |
| Bin | Moves the station to the Recycle Bin. |
| Disk | Saves the changes made to this row. |

Changes are marked and saved when you say so: with the disk button on the changed row, with **Save (n)** above the list, or with the save bar at the bottom of the page, which saves everything changed.

Above the lists:

- **Rescan FM / Rescan DAB** start a scan and show its progress. What a rescan keeps, adds and removes is described under [Scanning](Scanning). Rescan FM first asks which kind of scan to run, fast or detailed; the kind last used is offered, and the one you choose becomes the *FM Scan* setting.

![The Rescan FM dialog: a fast scan or a detailed scan, with what each does](images/station-manager-rescan.png)
- **Clear All FM / Clear All DAB** move every station of the list to the Recycle Bin, after confirmation.

### Adding a station by hand

A station the scan does not find (a mono FM station that was silent during the scan, a station too weak on the day) can be added through a [CSV import](CSV-Import-and-Export) with the *Extend* operation.

The DAB list works the same way:

![The DAB Radio tab of the Station Manager](images/station-manager-dab.png)

## Recycle Bin

Deleted stations are kept here until purged. **Restore** puts a station back in its list; **Purge** removes it for good; **Empty Recycle Bin** purges them all. A deleted station that a later scan finds again is flagged as available again and stays deleted until you restore it.

## Maintenance

![The Maintenance tab: plugin update and backup](images/maintenance-update.png)

| Section | For | Details |
| --- | --- | --- |
| Create Backup, Restore, Upload Backup, Backup History | Saving and restoring stations, settings and the block list | [Backup and Restore](Backup-and-Restore) |
| Import / Export Stations | CSV files | [CSV Import and Export](CSV-Import-and-Export) |
| Station Logos | How many stations have a logo; fetching them again | [Station Logos](Station-Logos) |
| Plugin Update | The installed version, the update channel, installing and going back | [Updating the Plugin](Updating-the-Plugin) |
| Dongle Report | The plugin's measurements on the dongle that is plugged in, as one file to send | [Dongle Report](Dongle-Report) |

## Artwork Block List

![The Artwork Block List tab](images/block-list.png)

One phrase per line. Text from a station that matches a phrase is not looked up as a song. See [Artwork and Metadata](Artwork-and-Metadata#the-block-list).

## While something uses the dongle

Scans, antenna tools and the dongle report need the dongle. A scan started while a station plays asks in Volumio whether to stop the station first; an antenna tool stops it, and the dongle report asks on the page before it does. A scan shows its progress as a percentage; the station that is playing is marked in its list.

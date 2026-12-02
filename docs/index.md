# Artwork Generator

![Artwork Generator](assets/logo.png){ width="160" }

Artwork Generator is a Jellyfin plugin that generates artwork for TV shows, films, standalone videos, collections, and folders using smart frame analysis, black frame detection, letterbox detection, and configurable styling. It makes episode posters, portrait series, season, and movie posters, thumbs, backdrops, and text logos, filling in missing or generic artwork with clean, consistent visuals.

!!! warning "Deprecated"
    Artwork Generator is deprecated in favor of [Bract](https://bract.siphonophore.org), part of Siphonophore. New features and fixes go into Bract, which installs from `https://repo.siphonophore.org/stable`. See [Move to Bract](SETTINGS.md#move-to-bract) to take the settings, designs, logo designs, and profiles here to it.

## How It Works

Artwork Generator scans video files, evaluates multiple frames, and selects strong candidates while avoiding fades, black screens, and letterboxed shots. The selected frame is turned into an image and optionally styled with configurable text such as a title or numbering. Seasons and series use frames from their own episodes, a film uses its own video, and a collection or folder uses the videos it holds.

Configuration is split into three parts:

* **Designs** set how a poster looks. Each design draws both portrait and landscape, so one design covers a tall series poster and a wide thumb, and the page previews both at once.
* **Logos** set how a text logo looks. They choose which name it uses, how that name is cleaned up, and its font and fill. A name split by a colon or dash can be drawn with either part large and the other small, and the letters can be filled with a frame from the show instead of a color.
* **Profiles** choose which images are made for series, seasons, episodes, films, standalone videos such as music videos and home videos, collections, and folders, and which design draws each. Anything not assigned to a profile uses the default.

Every image of one item draws from a shared set of frames, so a series' poster, thumb, backdrop, and photo logo show different shots from the same pool. A fixed seed on the **Settings** tab makes frame choice repeatable.

Every design and logo design can use nine bundled font families, so text looks the same on any server, and more .ttf and .otf fonts can be uploaded on the **Settings** tab.

A series poster shows only the show's name. Styles built around an episode number adapt to that. Cutout punches the name itself out of the overlay, and Timeline drops its progress bar.

## Getting a Poster

The plugin runs entirely as a Jellyfin metadata provider. There are two ways to get a poster.

* **Automatically**: a metadata refresh generates any image the item's profile turns on that the item is missing.
* **By hand**: open an item, choose **Edit Images**, and press the search button on an image type. Generated images appear alongside the usual providers, each rendered from a different frame, so you can pick the one you like instead of refreshing until a good frame comes up.

For series, season, and movie images, tick **Artwork Generator** under **Image Fetchers** for those item types in each library's settings. Jellyfin only asks enabled fetchers for images.

Use Jellyfin's own metadata refresh, on a library or a single item, to generate in bulk.

Next: [Installation](Installation.md).

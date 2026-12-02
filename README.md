<img src="docs/assets/icon.png" alt="Artwork Generator" width="96" align="left">

A Jellyfin plugin that generates artwork for TV shows, films, standalone videos, collections, and folders using smart frame analysis, black frame detection, letterbox detection, and configurable styling. It makes episode posters, portrait series, season, and movie posters, thumbs, backdrops, and text logos, filling in missing or generic artwork with clean, consistent visuals.

<br clear="left">

> [!WARNING]
> **Artwork Generator is deprecated in favor of [Bract](https://github.com/siphonophore-org/bract).** New features and fixes go into Bract. Install Bract and move your settings across with the steps below.

## Moving to Bract

Bract is part of [Siphonophore](https://github.com/siphonophore-org/siphonophore) and installs from the Siphonophore plugin repository:

```
https://repo.siphonophore.org/stable
```

1. In Artwork Generator, select **Settings > Move to Bract > Export for Bract**. It saves the settings, designs, logo designs, and profiles as one file.
2. Add the repository above under **Dashboard > Plugins > Repositories**, install **Bract** from the **Catalog**, and restart Jellyfin.
3. In Bract, open **Settings > Import** and pick the file.
4. Upload any uploaded fonts again in Bract, and tick **Bract** under **Image Fetchers** in each library that ticks **Artwork Generator**.

See [Move to Bract](https://jpkribs.github.io/jellyfin-plugin-artworkgenerator/SETTINGS/#move-to-bract) for the full steps and the [Bract documentation](https://bract.siphonophore.org) for the rest. Both plugins can stay installed while Bract is set up.

## Documentation

Installation, poster styles, design examples, and every setting are covered in the **[Artwork Generator documentation](https://jpkribs.github.io/jellyfin-plugin-artworkgenerator/)**.

Plugin repository URL for Jellyfin:

```
https://raw.githubusercontent.com/JPKribs/jellyfin-plugin-artworkgenerator/master/manifest.json
```

The bundled fonts, Anton, Bebas Neue, Lora, Montserrat, Noto Sans, Oswald, Playfair Display, Poppins, and Roboto, are by their authors and licensed under the SIL Open Font License 1.1, with each family's license beside its files in `Jellyfin.Plugin.ArtworkGenerator/Assets/Fonts/`.

## AI Disclaimer

Anthropic's Claude Code is utilized in the development and maintenance of this project.

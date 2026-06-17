# godot-deeplink-release

Project-owned mirror of the [Godot Deeplink Plugin](https://github.com/godot-mobile-plugins/godot-deeplink) release assets for [gd-plug](https://github.com/imjp94/gd-plug) consumption.

## Why a mirror?

gd-plug installs plugins by cloning git repositories and copying matched paths. The upstream Deeplink repo stores addon source under `addon/src/main/`, not the install-ready `addons/DeeplinkPlugin/` layout. GitHub release zip assets cannot be consumed by gd-plug directly. This mirror unpacks the official release zip into a git-cloneable layout.

## Usage (plug.gd)

```gdscript
plug(
    "cosmic-canopy-studio/godot-deeplink-release",
    {
        "include": ["addons/DeeplinkPlugin/", "ios/plugins/"],
        "tag": "v5.3-lacrossebosse.1",
    },
)
```

## Provenance

See [UPSTREAM.md](UPSTREAM.md) for upstream source, release tag, and SHA-256 digest.

## License

This mirror redistributes unmodified release artifacts under the upstream MIT license. See [LICENSE](LICENSE).

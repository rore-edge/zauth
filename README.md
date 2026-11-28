# zauth

Desktop TOTP authenticator for macOS.

## Running it

```sh
zuri run
```

## Building it

```sh
zuri bundle --format app
```

## Testing it

```sh
zuri test
```

## Layout

| Path | What it holds |
| --- | --- |
| `index.zu` | The entry point: re-exports `app`, and starts it when run. |
| `app/` | The application. What it exports, the project exports. |
| `tests/` | The tests, one file at a time, run by `zuri test`. |
| `assets/` | The app icon. `zauth.svg` and `zauth-small.svg`, its drawing for 32 pixels and below, are the sources, and `zuri icons` renders the `.icns`, `.ico` and Linux icons from them. |
| `project.toml` | The name, the version, and everything else about the project. |

## License

MIT

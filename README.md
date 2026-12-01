# scoop-bucket

Personal [Scoop](https://scoop.sh) bucket.

```powershell
scoop bucket add mkasa https://github.com/mkasa/scoop-bucket
scoop install mkasa/wezterm-mkasa
```

- `wezterm-mkasa`: unofficial WezTerm test build from
  [mkasa/wezterm](https://github.com/mkasa/wezterm). The manifest follows the
  newest release of that fork (checked hourly by GitHub Actions).

An earlier build can be installed by giving its version, for example
`scoop install mkasa/wezterm-mkasa@20261201-110018-a2be002e`. The versions
are the release tags of the fork without the `mkasa-` prefix.

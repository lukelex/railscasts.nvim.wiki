# Contributing

Railscasts changes should preserve the original visual language. The canonical
palette is `lua/railscasts/colors.lua`; new highlight colors, palette keys, or
derived values need an explicit rationale.

Prefer linking a new group to an established semantic, diagnostic, or diff role
instead of assigning a new direct color. Add a focused assertion for new
semantic categories and plugin integrations.

## Verify changes

Run the repository's complete Docker suite:

```sh
docker build --tag railscasts-ci .
docker run --rm railscasts-ci
```

Update the visual snapshot only after reviewing an intentional visual change:

```sh
docker run --rm --env UPDATE_SNAPSHOTS=1 --volume "$PWD:/workspace" railscasts-ci
```

Regenerate the real Neovim/Kitty gallery with:

```sh
scripts/capture_gallery.sh
```

Keep this Wiki and the repository documentation aligned whenever user-facing
behavior changes.

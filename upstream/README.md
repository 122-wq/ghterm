# Upstream patches

Changes from this repo shaped for [`muxy-app/extensions`](https://github.com/muxy-app/extensions),
so the Muxy maintainers can take the feature into their own extension instead of
a competing store listing.

## `files-photo-editor.patch`

Adds the photo editor to the official `files` extension (`extensions/files/`):
the same code as `extensions/files-photo/` here, minus the fork identity —
`manifest.name` stays `files`, the marketplace block stays Saeed Vaziry's, and
the version is bumped `1.21.4 → 1.22.0`.

```bash
git clone https://github.com/<you>/extensions   # your fork of muxy-app/extensions
cd extensions
git checkout -b files-photo-editor
git am ../files-photo-editor.patch

cd extensions/files
npm install
npm run build
node --test tests/*.test.mjs      # 51 pass
cd ../..
node scripts/validate.mjs files   # ✓ files
```

Then open a pull request against `muxy-app/extensions`. The commit message in
the patch is written to serve as the PR description.

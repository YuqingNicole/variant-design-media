# variant-design-media

Cover images and avatars served by https://variantdesign.xyz. They are kept apart from
[variant-design-skill](https://github.com/YuqingNicole/variant-design-skill) so that
installing the skill does not download them.

- `covers/<reference id>-<hash>-<width>.webp`: a cover at four widths, 360, 640, 960 and 1280 px.
- `covers/avatar-<hash>.webp`: an author's avatar, at most 84 px wide.

The files are written by `website/scripts/covers.mjs` in variant-design-skill, and the
site's build downloads them from the `main` branch. Do not edit them by hand. How it
works, and how to have an image removed, is in
[docs/covers.md](https://github.com/YuqingNicole/variant-design-skill/blob/master/docs/covers.md).

The images belong to their owners and carry no open licence. See [NOTICE](NOTICE).

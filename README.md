# CsoundQt website

Source for the [CsoundQt](https://csoundqt.github.io) website, built with
[Zensical](https://zensical.org). The site configuration lives in
`zensical.toml`.

Content is organised under `docs/`:

- top-level pages (`About`, `Install`, `Contribute`, `Help`) live directly
  under `docs/`
- the news/blog articles live under `docs/news/posts/`
- news authors are defined in `docs/news/.authors.yml`
- images live under `docs/images/` and videos under `docs/videos/`
- the current reference manual lives under `docs/reference/`
- the old (2015) manual pages are kept under `docs/legacy/`

## How to change the site

You need Python 3 and Zensical (`>= 0.1.7`, as used by the GitHub Actions
workflow):

```sh
$ pip install zensical
```

To preview the site locally while editing:

```sh
$ zensical serve
```

To build the static site into `site/`:

```sh
$ zensical build --strict
$ cp -r .well-known site/
```

Add or edit Markdown files under `docs/`. The navigation is defined in
`zensical.toml`.

### Images and videos

Store images in `docs/images/` and link them from content with
`/images/<filename>` (news posts may also use `../../images/<filename>`).
Store videos in `docs/videos/` and embed them from news posts with:

```html
<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/example.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

### News posts

News items go into `docs/news/posts/` and must start with YAML front matter
containing at least `title`, `date` and `authors`, for example:

```yaml
---
title: Version 9.9.9 Released
date: 2026-09-06
authors:
  - tarmo
tags:
  - release
---
```

Author keys must match an entry in `docs/news/.authors.yml`. The `avatar`
field must be a full URL or an absolute site path — do not use a `data:` URI,
because the blog theme prepends a relative path and the image will fail to
load:

```yaml
authors:
  tarmo:
    name: Tarmo Johannes
    description: Maintainer of CsoundQt
    avatar: https://github.com/tarmoj.png
```

## Publishing

On every push to the `master` branch a GitHub Actions workflow builds the site
(`.github/workflows/build-site.yml`) with `zensical build --strict` and
publishes it with GitHub Pages. The workflow also copies the `.well-known/`
folder (used for FlatHub verification) into the build output.

## Hosting


The site is also used for hosting the `getcsound` installer

### Command Line Instal {.tabset}

#### Linux / macOS

```
curl -fsSL https://csoundqt.github.io/getcsound.sh | bash
```

#### Windows

```
TODO
```

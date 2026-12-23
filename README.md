# Lumocs: A Documentation Theme for Lume

> [!WARNING]
> **Lumocs is deprecated** and no longer developed. Use
> [Ombryt](https://github.com/Hexagon/ombryt) instead: a static site generator
> in a single binary, with a built-in documentation theme
> ([documentation](https://ombryt.56k.guru)).
>
> Existing sites keep working with the versions of Lumocs and Lume they are
> pinned to. Ombryt's `docs` theme builds its navigation from the same `title`,
> `nav_order` and `parent` front matter, but it does not use Lume, so
> `_config.ts`, Lume plugins and custom templates do not carry over. See
> [Coming from Lumocs](https://ombryt.56k.guru/guide/docs-sites/#coming-from-lumocs).

Lumocs is a sleek stand-alone documentation theme for Lume, similar to
"just-the-docs" for Jekyll. Explore the full details in the
[Lumocs Documentation](https://lumocs.56k.guru).

## Features

- Design and layout **tailored for documentation**.
- Automatic light/**dark mode** by user preference.
- **No configuration** needed, **works great and looks great** out of the box.
- Generates a documentation website from **markdown**-files, using extended
  `markdown-it` syntax.
- **Easy to customize** using `_data.json` and the `_includes`-folder.
- Mobile-**responsive design**.
- Ready for deployment on **GitHub Pages**.
- **Hierarchical navigation** with up to three content levels.
- Built with **modern tools**: Deno and Lume.

## Quick Setup

Check out the
[Getting Started](https://lumocs.56k.guru/usage/index.html)-section of the
official documentation, or familiarize yourself with the required configurations
in the provided [demo-repository](./demo-repository). This includes the
`_config.ts`, `_data.json`, `deno.json`, and sample Markdown content `index.md`.

## Build Command

- Use `deno task serve` to start a local development server, or `deno task lume`
  to compile your site to the `_site` subfolder.

## License

Lumocs is licensed under the MIT License.

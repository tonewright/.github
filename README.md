<h1 align="center">Tonewright</h1>

<p align="center">Start a README for a public Tonewright project.</p>

<p align="center">
  <a href="templates/README.md.tmpl">Copy the template</a> ·
  <a href="#adapt-it">Adapt it</a> ·
  <a href="#examples">Examples</a> ·
  <a href="profile/README.md">Organization profile</a>
</p>

## Start a README

Open the [template](templates/README.md.tmpl), copy its raw contents and paste them into
`README.md` at the root of your new repository. GitHub does not add this file automatically.

With GitHub CLI, you can also download a working copy from the new repository's directory.
This keeps an existing `README.md` intact.

```sh
gh api repos/tonewright/.github/contents/templates/README.md.tmpl -H "Accept: application/vnd.github.raw+json" > README.template.md
```

Edit the copy, then rename it to `README.md` or merge it into the existing README.

## Adapt it

1. **Name the task.** Use the project's display name for `{{project}}` and its GitHub repository
   name for `{{repo}}`. Give readers one sentence about what they can do.
2. **Check the badges.** Use the actual workflow filename, default branch, runtime or toolchain
   version and license. Link the runtime badge to its source, such as `Cargo.toml` or `package.json`.
   In Shields URLs, double literal hyphens, as in `GPL--3.0--or--later`.
   Omit badges for things the project doesn't have.
3. **Show one result.** Start with a concrete input and what changes. Use a tested install
   command or dependency declaration. Pin Git dependencies to a published tag or a commit.
   Set the code fence language to match the snippet, such as `toml` for a Cargo dependency.
   Keep a short example visible and fold longer setup into `<details>`.
4. **Keep the useful sections.** Put a demo first when readers can try it immediately.
   Use a table for real choices. Include performance when you can give a reproducible
   measurement or a useful benchmark command. Update the navigation to match. Add links
   to a design guide, changelog or credits when the project has them.
5. **Preview the finished page.** Search for `{{`, remove unused sections and editing notes,
   follow each link, check image descriptions and run the example from a clean checkout.
   Keep only project links that exist. Remove the working copy if you merged its contents.

## Examples

| If a reader wants to… | Start with |
| :--- | :--- |
| Understand a file before installing a library | [Stave](https://github.com/tonewright/stave#readme) opens with a switch and the file that controls it. |
| Try an interactive demo | [Tactile](https://github.com/tonewright/tactile#readme) shows the result and links to an offline demo. |
| Choose between several APIs | [Legato](https://github.com/tonewright/legato#readme) compares solvers and folds the complete example below the installation steps. |

For an app, release page or website, lead with the download, setup or contributor workflow
its readers need. The [organization profile](profile/README.md) has its own layout and translations.

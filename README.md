# Open Inwoner Design Tokens

[![npm](https://img.shields.io/npm/v/@open-inwoner/design-tokens.svg?logo=npm)](https://www.npmjs.com/package/@open-inwoner/design-tokens)

The Open Inwoner Platform (OIP) project has the goal to follow the [NL Design System](https://github.com/nl-design-system). We organize the design tokens in JSON files and use them within the Open Inwoner
backend project.

For any component that OIP has that corresponds with a community component, we use the community
classes. But for any component that OIP has that does not have an NLDS equivalent, we use our own
OIP prefix tokens. We also set OIP (brand/component) tokens in case we have certain values that are
used repeatedly, like for example `border-radius`.

Long term goal is to make it possible for different municipalities to make their own design-tokens
and then simply switch themes in OIP.

## How it works

The design tokens are specified in JSON files, which are picked up and merged using the
[style-dictionary](https://www.npmjs.com/package/style-dictionary) library. The resulting packages
include various build targets, such as CSS variables files, SASS vars... to be consumed in downstream projects.

The draft [Design Token Format](https://design-tokens.github.io/community-group/format/) drives the structure of these design tokens.
We use the updated W3C DTCG format; all properties defined by this format are prefixed with the dollar sign (`$`).
This convention will also be used for any new properties introduced by future versions of this spec (where `$value` is a reserved word).

**Using tokens**

If you are only _consuming_ the design tokens, the easiest integration path is adding the
NPM-package in your own project.

## Contributing

When adding new tokens/components, please only use branch-names and commit names like 'feat', 'fix', and 'chore'.

When creating an issue and/or creating a PR: only use a hashtag in the issue numer and commits if they refer to anything inside this Open Inwoner Design Tokens repository itself.
Do not use a hashtag when referring to external repositories because they will refer to the wrong internal issue-numbers here.

For example: do create a commit like "feat: [1234] add button tokens"

And _not_ "feat: [#1234] add button tokens" - since the hashtagged #1234 issue does not exist yet here, but will exist in future, meaning past commits and blames will become wrongly linked.

## Adding new styles = new tokens

When adding new tokens and their token values, this package will need to be updated, so consumers can install the new update.

Change the version number in `package.json` and run `npm install` to generate the new lockfile, then push for a new pull request.

After merging: only push a git "tag" with the exact same name as the version number. So a format like `0.1.23` is accepted, a format like `v0.1.23` is not.

When the git "tag" is pushed, the new version will automatically be published on npmjs (authorization is done with trusted publishing).

Note about versions: we mostly only use a minor update when adding new tokens, so 1.11.1 would jump to 1.12.0. The last version space is only used for bug fixes, so if version 1.2.0 has a bug fix, you must use 1.2.1 for the new version.

## Add this package to your project

This package can be added to your project as an NPM node module: after building the node, you will
only need to work with its rendered CSS. The easiest integration path is adding the NPM package as dependency to your project:

```bash
npm install --save-dev @open-inwoner/design-tokens
```

This gets the node module from https://www.npmjs.com/package/@open-inwoner/design-tokens

## Usage

Install the necessary modules (from inside the `open-inwoner-design-tokens` directory):

```bash
npm ci --legacy-peer-deps
```

Generate the CSS files

```bash
npm run build
```

Import the CSS in your own CSS files by using our theme class in your Master HTML template

```HTML

<html lang="nl" class="view openinwoner-theme">
```

```css
.openinwoner-theme {
  ...
}
```

## Contributing

When adding new tokens/components, please only use branch-names and commit names like 'feat', 'fix', and 'chore'.

When creating an issue and/or creating a PR: only use a hashtag in the issue numer and commits if they refer to anything inside this Open Inwoner Design Tokens repository itself.
Do not use a hashtag when referring to external repositories because they will refer to the wrong internal issue-numbers here.

For example: do create a commit like "feat: [1234] add button tokens"

And _not_ "feat: [#1234] add button tokens" - since the hashtagged #1234 issue does not exist yet here, but will exist in future, meaning past commits and blames will become wrongly linked.

## Developing and using tokens

In case you do not just wish to consume, but add completely new tokens or adjust their values, we recommend installing the package locally and using npm workspaces or `npm link` for the least-friction experience. You can include the package as a git-submodule and leverage npm workspaces with instructions in the downstream projects.

This allows you to create atomic PRs with design token changes, while being able to develop against the newest changes.

Run:

```bash
npm start
```

to start the watcher which will re-build on changes.

To prettify files:

Run:

```bash
npm run format
```

## Naming pattern

Because of the way style-dictionary works, you have to pay close attention to the structure of the
tokens. E.g. if you have two tokens definition files like:

```json
{
  "oip": {
    "color": {
      "fg": {
        "$value": "#000000"
      }
    }
  }
}
```

```json
{
  "oip": {
    "color": {
      "fg": {
        "muted": {
          "$value": "#000000"
        }
      }
    }
  }
}
```

Then only `--oip-color-fg` will be emitted since the merged object sees a `value` key at the
`oip.color.fg` path.

You can usually avoid this by sticking to a structure adhering to:

```
<prefix>.<component>.<modifier>.<UIState>.<CSSProperty>
```

Where `UIState` can be blank or a value like `hover`, `active`...

Alternatively, if the structure is not that important, you can put the tokens on the same level,
e.g.:

```json
{
  "oip": {
    "color": {
      "fg-muted": {
        "$value": "#000000"
      }
    }
  }
}
```

The latter form is harder to keep track off across files though.

### Add as a submodule instead of NPM

From the root folder of your project:

```bash
cd open-inwoner-design-tokens

git submodule add git@github.com:maykinmedia/open-inwoner-design-tokens.git

git status

git submodule update --init
```

Do not forget to commit these changes to your repository.

If you are using Github actions, add these to your script:

```bash
      - uses: actions/checkout@v3
        with:
          submodules: 'true'
```

In order to update an existing Git submodule, you need to execute the “git submodule update” with
the “–remote” and the “–merge” option.

```bash
git submodule update --remote --merge
```

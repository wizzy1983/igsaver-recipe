# igsaver-recipe

Signed configuration for a small private family app. There is nothing to install here.

The app reads only `recipe.signed.json` from the latest release, and only if its signature matches a key built into
the app; anything unsigned or changed is ignored. `recipe.json` is the readable copy of what was signed.

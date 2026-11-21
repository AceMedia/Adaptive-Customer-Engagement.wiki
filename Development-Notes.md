# Development notes

This page is for practical maintenance and contributor context.

## Repository shape

- `adaptive-customer-engagement.php` bootstraps the plugin
- `includes/` holds the PHP classes
- `assets/src/admin/` holds the source admin app
- `assets/src/frontend/` holds the frontend tracker
- `assets/build/` holds generated build assets

## Build commands

From the plugin directory:

```bash
npm install
npm run build
```

## Validation expectations

When I touch PHP, I want the changed files checked with:

```bash
php -l path/to/file.php
```

When I touch the admin or frontend JavaScript, I want the assets rebuilt so the working copy stays in step with the source.

## Multisite and plugin-interaction notes

The current build now has a few extra guardrails that matter when this plugin sits beside other AceMedia plugins:

- plugin-owned bootstrap constants are plugin-specific rather than short generic ACE names
- plugin-owned admin page slugs are plugin-specific as well
- internal plugin asset, admin, and REST bootstrap URLs are normalised so mapped multisite subsites do not accidentally inherit the primary domain

If I change any of that behaviour, I want the wiki and setup notes updated as part of the same work because those details directly affect live deployment and debugging.

## Documentation expectations

I want the documentation to stay aligned across:

- `README.md`
- `readme.txt`
- the GitHub wiki
- `AGENTS.md`

If behaviour, setup, reporting surfaces, or roadmap position changes, the docs should be refreshed as part of the same piece of work.

## Writing style

Documentation should stay in British English and read as though I wrote it.

GitHub issue comments and issue bodies can include the repository’s AI summary convention, but the wiki should read like normal project documentation and should not carry those summaries.

## PHP 8.6 Lambda packaging

I use `ZipArchive::openString()` and `closeString()` when both methods exist and the template plus encoded snapshot total up to one mebibyte. This avoids temporary archive files for small packages. Larger inputs and older PHP keep the disk path. The archive entries and base64 return contract stay the same, and invalid JSON fails before allocating a temporary archive.

I verify this with `php tests/php86-memory-zip-test.php`. The offline matrix covers PHP 7.4, 8.1, 8.5 and 8.6, including archive contents, Unicode, size fallback, cleanup and unavailable temporary storage. These checks do not contact AWS or deploy anything.

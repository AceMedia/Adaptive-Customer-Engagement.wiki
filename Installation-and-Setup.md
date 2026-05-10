# Installation and setup

This page is the practical starting point for getting Adaptive Customer Engagement running locally or on a live WordPress install.

## Requirements

- WordPress 6.0 or newer
- PHP 7.4 or newer
- Node.js 18 or newer if I am building from source
- npm 9 or newer

## Installing from source

1. Put the plugin into `wp-content/plugins/Adaptive-Customer-Engagement`.
2. From the plugin directory, run:

   ```bash
   npm install
   npm run build
   ```

3. Activate **Adaptive Customer Engagement** in wp-admin.

## What happens on activation

On activation, the plugin creates its schema and prepares its core settings so the tracking and admin surfaces are ready to use.

The main plugin bootstrap lives in `adaptive-customer-engagement.php`, and the schema is managed through the database layer under `includes/Database/`.

## First setup pass in wp-admin

Once the plugin is active, I generally work through setup in this order:

1. **Tracking**  
   Decide whether I want pageviews, downloads, click-to-call events, and native form submissions tracked.

2. **Privacy**  
   Review retention windows, Do Not Track behaviour, internal-IP handling, and the default admin-user exclusion.

3. **Phone numbers**  
   Add a default number first, then any source- or page-specific routing rules.

4. **Enrichment**  
   Choose a provider only if I want company enrichment switched on.

5. **Amazon Connect**  
   Save the identifiers and regional settings I want ready for the later integration phase.

6. **AI**  
   Leave this as configuration groundwork for now unless I am extending the future AI phase.

## Frontend number placeholders

I can place these in templates, blocks, or rendered content:

```html
<span data-ace-phone="default">Loading…</span>
<a href="#" data-ace-phone-link="default">Call us</a>
```

The frontend script resolves the most appropriate number for the current page and source context, then replaces the text or `tel:` link.

## Sample data

If I want to review the admin UI before I have real traffic, I can seed the local sample dataset from the dashboard. That fills the plugin with recent-looking sessions, companies, calls, top pages, WooCommerce interest, and tracking numbers.

## Recommended live rollout

When I am rolling this out on a real site, I usually treat it like this:

1. activate the plugin
2. review privacy settings first
3. add a default phone number
4. check that the frontend number replacement behaves as expected
5. confirm events are reaching the dashboard
6. only then switch on any enrichment provider

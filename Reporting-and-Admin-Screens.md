# Reporting and admin screens

The admin app is where the plugin becomes useful day to day.

I do not want a pile of raw tables. I want reporting surfaces that help me move from a trend to the underlying record quickly.

## Dashboard

The dashboard is the quickest summary view of what is happening.

It already surfaces:

- high-level metrics
- recent top pages
- engaged traffic trends
- call-intent summaries
- commerce-interest signals
- shortcuts into saved reporting segments
- sample-data controls

## Sessions

The sessions screen is for understanding individual journeys and filtered traffic patterns.

I can use it to:

- search by terms and date range
- review attribution and engagement context
- inspect confidence and source/provider patterns
- export the current filtered view
- open a single session detail view

The session detail view can now include linked call context and stronger commerce-interest summaries.

## Companies

The companies screen builds on enrichment and repeat-visit behaviour.

It helps me identify:

- recurring business traffic
- likely organisations behind visits
- session volume and recency
- call activity connected to those companies
- stronger priority leads worth follow-up

Company names link into detail views, and the detail screens now include recent call context so I do not have to bounce back and forth constantly.

## Calls

The calls screen is the current reporting layer for stored call records.

It includes:

- call summaries and charts
- top call-driving pages
- matched and unmatched call filtering
- CSV export of the filtered view
- linked drilldowns into sessions, companies, and numbers
- a single call detail view for focused review

## Chats

The chats screen is the reporting surface for stored frontend assistant conversations.

It gives me:

- a list of captured frontend chat conversations
- transcript drilldowns
- links back to related sessions and matched companies where available
- filtered export for follow-up or review

This is useful now that the assistant is grounded in company and product context, because I can see what people are actually asking before I decide what to tune next.

## Phone numbers

The phone numbers screen now behaves like a setup page rather than a raw report.

That means I can:

- add new numbers cleanly
- edit routing rules
- review defaults and active/inactive numbers
- jump into a number detail view
- keep Amazon Connect identifiers with the number configuration

## WooCommerce interest

The WooCommerce reporting view does not try to replace order analytics.

Instead, it focuses on interest and repeat attention:

- top products
- top categories
- repeat-interest patterns
- linked sessions and companies showing those signals
- filtered export for review elsewhere

## Saved reporting segments

Saved segments let me preserve useful filter combinations across:

- sessions
- companies
- calls
- WooCommerce reporting

The dashboard can then expose shortcuts back into those saved views, which makes repeat analysis much quicker.

## Navigation and detail behaviour

The admin app now leans on route-based takeover views for single records. That keeps the right-hand column focused on the actual selected session, company, call, or number, instead of trying to squeeze a detail view beside a still-busy report.

The same principle now carries into the frontend assistant too: the first matched source is shown more prominently, and any additional source options stay collapsed until expanded.

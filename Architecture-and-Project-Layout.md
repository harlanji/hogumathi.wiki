Sofar we're built in a monorepo with main and premium branches. We'll also add a develop branch and cut releases onto main.

We're still figuring out the exact structure, for example the content of this wiki page may better fit in the doc directory once we've solved issue #1 (import into Git).

The project is structured as Python modules (p = preimum / early access):

* hogumathi_app - the main project
  * content_system.py - reigster_content_source, get_content, get_all_content
  * view_model.py - exposes common view model strcture like FeedItem, FeedServiceUser, Collection, etc.
  * __main__.py - the main app logic that runs Flask and hooks everything into it.
* lib
  * twitter_v2
  * mastodon_v2
  * flask_bootstrap5 (p)
  * email_source (p)
* extensions
  * twitter_v2_facade
  * mastodon_v2_facade
  * feeds_facade (p)
  * twitter_archive_facade
  * twitter_v2_live_facade (p)
  * youtube_v3_facade (p)
  * instagram_facade (p)
  * nostr_facade (p)
  * email_facade (p)
  * brands (p)
  * theme_bootstrap5 (p)
  * instagram_embed_facade
  * instagram_facade (p)

Each extension can be as simple as a single .py file, and fully expanded is structured as:

* X_facade
  * facade.py - the Flask routes exposed as a Blueprint
  * content_source.py - service layer, maps from an API to the hogumathi_app.content_system API
  * view_model.py - maps from service layer to hogumathi_app.view_model constructs
  * __init__.py - exposes the Flask Blueprint and common functions like register_content_souces
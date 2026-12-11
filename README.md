[![Uptime Robot status](https://img.shields.io/uptimerobot/status/m799403964-54aee83dd26a746883b46711)](https://stats.uptimerobot.com/yQ9UV0vNU3)
[![GitHub Release](https://img.shields.io/github/v/release/slaxor505/OpenPlantbook-client)](https://github.com/slaxor505/OpenPlantbook-client/releases)

# OpenPlantbook
This is a repository for Open Plantbook Cloud and Client release notes, documentation and sample clients.

## Requirements
To use this API you need to log in to Open Plantbook web UI at https://open.plantbook.io and generate API credentials. The credentials are client_id and client_secret. API authentication implements OAuth2 standard Client Credentials Grant flow.

## Documentation
- [Interactive API documentation (Swagger UI)](https://open.plantbook.io/api/docs/) — browse endpoints, see schemas, and send live requests with **Try it out**
- [API reference (ReDoc)](https://open.plantbook.io/api/redoc/)
- [OpenAPI 3.0 schema](https://open.plantbook.io/api/schema/) — machine-readable spec for code generators and tooling
- [Web UI documentation](https://github.com/slaxor505/OpenPlantbook-client/wiki)
- [YouTube playlist with guides](https://youtube.com/playlist?list=PLyPCj53VRBzTxSTZ-LWfsmO-aSqUt-tJv&si=WkjvEjKBbcK8KyUl)

## Support Open Plantbook
If Open Plantbook is useful to you, you can support its continued development:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub-Sponsor-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/slaxor505)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/slaxor505)

## Cloud Service Status
- API: [![Uptime Robot API](https://img.shields.io/uptimerobot/status/m799404053-3eeae305c5d487b7bc9d946c?style=flat)](https://stats.uptimerobot.com/yQ9UV0vNU3)
- WEB: [![Uptime Robot status](https://img.shields.io/uptimerobot/status/m799403964-54aee83dd26a746883b46711?style=flat)](https://stats.uptimerobot.com/yQ9UV0vNU3)
- [Uptime status page](https://stats.uptimerobot.com/yQ9UV0vNU3)

## Open Plantbook Cloud release notes:

## release 202612-11 (11 December 2026)
**Maintenance release: Security updates**

- Updated the web framework and supporting libraries with security fixes.

## announcement 202612-03 (3 December 2026)
**New integration: [Open Plantbook Agent Skills](https://github.com/slaxor505/openplantbook-agent-skills)** — lets AI assistants such as Claude Code, OpenAI Codex and OpenClaw search plants, read care information and manage user plants through the Open Plantbook API. See the repository for details.

## release 202610-30 (30 October 2026)
**Milestone: A growing, evolving public plant database**

- New feature: **Plant request processing and notifications** — user requests are now being processed, and you will be notified when a plant you requested is added to the public database.
- Ongoing updates will add requested plants and gradually verify and improve existing entries, making the public database more dynamic.

**Roadmap — planned updates**

- **Verified plants and common names** — verified status will be shown for common names and plant entries. Fully verified plants will have both verified names and verified plant data.
- **Community contributions** — you’ll be able to submit your User Plants for review, with approved entries added to the public database as verified plants.

## release 202607-27 (27 July 2026)
**Maintenance release: Platform security, reliability, and long-term support**

- Upgraded the underlying Open Plantbook Cloud platform to a current long-term-support foundation for improved
  security, reliability, and maintainability.
- Strengthened protection of API client credentials. Existing client IDs and secrets continue to work, so no
  credential regeneration or integration changes are required.

## release 202607-08 (8 July 2026)
**Milestone: New OpenClaw AI Agent integration for Open Plantbook** — users can connect Open Plantbook knowledge and workflows to AI assistants for easier plant lookup, care review, and user-plant management.

- New integration: **OpenClaw AI Skill for Open Plantbook** — enables AI assistants to work with Open Plantbook using structured API workflows.
- The skill can help users search plants, retrieve plant details, review care information, check environmental thresholds, and prepare user-plant create/update payloads with schema validation.
- Published on ClawHub: https://clawhub.ai/slaxor505/skills/openplantbook

## release 202606-28 (28 June 2026)
**Milestone: Self-hosted interactive API documentation** — the API is now fully documented and explorable directly on the Open Plantbook server.

- New feature: **Swagger UI** at [`/api/docs/`](https://open.plantbook.io/api/docs/) — browse all endpoints, read request/response examples, and use **Try it out** to send live API calls from your browser
- New feature: **ReDoc** at [`/api/redoc/`](https://open.plantbook.io/api/redoc/) — a clean, readable API reference
- New feature: **OpenAPI 3.0 schema** at [`/api/schema/`](https://open.plantbook.io/api/schema/) — always in sync with the running server; use it with code generators, CI validation, or your own tooling
- Visiting [`/api/`](https://open.plantbook.io/api/) now redirects straight to the interactive docs
- **Session-friendly for developers** — when logged into the web UI, Try-it-out works with your browser session on the same site (handy for quick experiments without juggling tokens)
- Dark mode, persisted authorization, and richer endpoint descriptions

## release 202605-25 (25 May 2026)
- Security Feature: Show OAuth Client Secret only once after generation

## release 202605-23 (23 May 2026)
- New feature: **`include` query parameter** on Plant Detail API — controls which optional data categories appear in the response, e.g., `?include=care`, `?include=care,poison`. The special value `*` includes every known category. Backward compatible: optional categories are omitted by default.
- Currently supported categories: `care` (soil, sunlight, watering, fertilization, pruning)
- API docs updated

## release 202605-22 (22 May 2026)
**Milestone: Open Plantbook now provides general plant care information!** This marks a significant step beyond environmental thresholds — the platform now covers how to actually care for your plants.

- New feature: **Editable Care information** — sunlight, watering, fertilization, pruning, and soil fields can now be filled in when creating or editing user-plants. Each field includes a tooltip with guidance and a live character counter.

## release 202605-18 (18 May 2026)
- New feature: **Care information section** on plant details pages — care guidance (sunlight, watering, fertilization, pruning, soil) is now displayed with icons and tooltips below the Environment thresholds card.

## release 202605-11 (11 May 2026)
- Enhancement: Expose `origin` field via Plant Details API endpoint

## release 202605-02 (2 May 2026)
- Enhancement: Expose PlantCreation endpoint via Browsable API, which allows creation of new plants via UI using JSON payload. See Browsable API at [Docs](https://open.plantbook.io/docs/) page.

## release 202604-27 (27 April 2026)
- New feature: **My Sensors** — view all your plant sensors in one place, with pagination and easy navigation
- New feature: Introduced **User Settings** — with the very first setting which controls whether your anonymously uploaded sensors can be linked to your profile so it can be used in future dashboards and plant's insights. Still, no extra private data is stored.
- Minor UI enhancements

## release 202604-25 (25 April 2026)
- Introduced password reset for non-social login accounts
- Minor UI fix: grey text on a dark background

## release 202604-07 (07 April 2026)
- Added user-friendly description to every field across all plant forms
- Added unit labels for plant threshold fields in UI forms

## release 202603-28 (28 March 2026)
- Cache-busting query param to `image_url` based on object modified time (fallback: size) to avoid stale CDN caches. Docs: [Cache Busting](https://documenter.getpostman.com/view/12627470/TVsxBRjD#c6cb33f4-e2c3-47d9-b086-786664db24d0)
- CDN Caching mechanism overhaul
- Rate-limit enforcement
- Maintenance and security updates

### release 202509-22 (22 September 2025)
- New API Feature: API Plant Detail — Alias Override by Language
- Added optional `lang` query parameter which accepts language code. When 'lang' parameter provided and a matching common name exists, the response `alias` is overridden with that common name.
- Updated both [API](https://documenter.getpostman.com/view/12627470/TVsxBRjD) and [UI](https://github.com/slaxor505/OpenPlantbook-client/wiki#index) documentation

### release 202509 (8 September 2025)
- New feature: International Common Names for both Public and User-plants
- UI: Add Common Name forms have autocomplete suggestions to avoid typos and duplicates
- UI: Browse Plants page now displays additional Common Names
- UI: Added Plant's Origin field
- UI: Updated Plant operations and Plant details pages to group fields by category
- Both API and UI Plant Search now search across multilingual Common Names
- Minor UI fixes and improvements
- Security updates

### release 202502 (17 February 2025)
- Fixed issue when user can't delete User-plant if it has been copied by other users
- Framework and libraries updates

### release 202501 (8 January 2025)
- Added ability to upload plant images in UI. Now you can upload images for your User-plants.
- Added display_pid validation in UI and API
- Internal updates
- Framework and libraries updates

### release 202412 (11 December 2024)
- Completely rebuild Public and User Plants Operations UI and Backend. Now operations are just simple and straight forward Edit & Copy. [Read more](https://github.com/slaxor505/OpenPlantbook-client/wiki/Plants-operations)
- New Copy operation for own User-plants 
- Browse User-plants now includes users' Copied/Cloned plants
- Added auto-generated PID field to all Plant Operation forms for convenience
- Updated text labels in Plant Operation forms
- Changing "Scientific name" creates a new User-plant
- Don't allow to modify display_pid when Edit plants
- Internal updates
- Changed license for this repository to MIT

### release 202410 (27 October 2024)
- Added PID to Plant Detail form
- Fixed issue where empty field in JSON time series cause upload error. Now empty values are ignored since they are optional as per JSON Timeseries spec.
- Adjusted some text messages in UI
- Security updates

### release 20240605 (5 June 2024)
- Major Web framework upgrade
- Components and libraries updated to the latest

### release 20240601 (1 June 2024)
- Sensor page now display live World Sensor Map where plants and its sensors can be mapped to countries
- Removed Facebook login due to its restrict policies
- Internal maintenance improvements

### April 2024
Introducing [OpenPlantbook Dotnet library](https://github.com/denxorz/OpenPlantbook-client-dotnet). 
This library adds support of OpenPlantbook API for DotNet apps.

### release 202401 (3 January 2024)
- Improvements in Sensor-data API and functionality
- Performance improvements for Grafana Dashboard
- Changes location_country to ISO 2 char code including DB model and validation
- Service reliability improvements
- Web framework and libraries updates

### October 2023

Introducing [OpenPlantbook SDK for Python](https://github.com/slaxor505/openplantbook-sdk-py). 
Using this SDK you can easily integrate your Python application with OpenPlantbook without wrestling with OAuth and API calls.

### release 2307 (25 July 2023)
**Release highlights: Ability to browse and use other users' plants and submit request for a missing plant.**

Our users have already created many plants and starting from this release others can benefit from it. If in UI "Browse DB" no plants (Public-plants) have been found then you can search in users' plants as well. In doing so you can then add (by cloning or linking) other users' plants to "My-plants" so they are available for your integrations.
If the plant, you need, is still not found in users' plants, you can submit a request for the missing plant. These requests will help to find the most demanded missing plants, so we or the community can add them later. The plan is to expose these requests to all of our users so the community can help.  

**All changes and new features:**
- New UI Form to see plants' details and their images
- Ability to Browse other users' plants (user-plants)
- Ability to CLONE or LINK other users' plants (user-plants) to My-Plants
- Ability to request missing plant
- UI revamp, better navigation with breadcrumbs
- Security and reliability updates
- Released Python [json_timeseries for Python](https://pypi.org/project/json-timeseries) library. The library supports [JTS spec](https://docs.eagle.io/en/latest/reference/historic/jts.html) and handles time series data using JSON. The library can be used to integrate with OpenPlantbook Sensor-data API. 

**Roadmap**
- Ability to upload plants' pictures in UI
- Allow to search users' plant (user-plants) via API
- Ability to add and see multiple common names of the plants including in different national languages
- Ability to add, modify and see general information about plants in UI and via API
- Ability to specify alternative thresholds for different seasons of the year (summer, winter, etc.)

### release 2302 (18 February 2023)
**Fully functional Sensor-Data UI**
UI is fully wired using Grafana to display Sensor's data.

- Added initial Grafana dashboard for sensor data
- Changed "supported measurements" for Sensor-upload end-point to be the same as rest of API
- Rework to handle internal asynchronous operations
- Internal platform resilience works

### release 2212 (13 December 2022)
**API-key authentication and CORS header**

- Introduced API-key authentication for Plant's "search" and "detail" endpoints including UI to enable it
- Enabled CORS headers for all "plant" endpoints so it is now possible to make calls from front-end with API-key
- Authentication related documentation updated - see [Authentication](https://documenter.getpostman.com/view/12627470/TVsxBRjD#56623c2d-7182-4b70-b31c-5cb8ed7b38c2)

### release 2211 (30 November 2022)
**Introduction of a major new feature**

Ability to share and browse Plants' sensor data. This is completion of phase one. 
The feature will allow users to share their own and see other users plants' sensor data. For example, if you grow Rose in Norway then you will be able to see environment conditions where these Roses are grown around the world. Moreover, you are not limited to the plants you have, and you will be able to see all users plants sensor’s data which Plantbook have been collected. It will include location (a country and perhaps city) where a particular plant grows bundled with its sensor data. The motivation for users to share their plant’s sensor data is you will be able to see others data if you are sharing yours. Displayed information will be anonymous and only include approximate location, sensor data and related plant.
You can start development of your integration now. Sensor-data endpoints documentation [here](https://documenter.getpostman.com/view/12627470/TVsxBRjD#9728f561-a05b-4886-ba29-25722819150c). Any feedback is always welcome.
Next phase is to introduce UI to browse uploaded senor data from around the world. 

API updates and changes (see [API documentation](https://documenter.getpostman.com/view/12627470/TVsxBRjD) for details):
- Introduced 2 new end-points for sensor-data uploading. (see [API documentation](https://documenter.getpostman.com/view/12627470/TVsxBRjD#9728f561-a05b-4886-ba29-25722819150c) for details)
- POTENTIAL BREAKING CHANGE: Partly standardized API error responses to comply with JSON API standard. All new and some existing endpoints use new format now. In next release, all endpoints will use it. It only affects JSON response payload. Error codes are the same. (see [format details](https://drf-standardized-errors.readthedocs.io/en/latest/error_response.html)) 
- Minor bug fixes

UI updates:
- Added Menu and Page-placeholder for "Sensor Data"
- Minor UI improvements

Maintenance:
- Updated web framework and libraries to secure versions.
- Improved internal reliability and manageability

### release 2209 (19 September 2022)
UI updates:
- Added validation when saving a modified Public Plant. User cannot save modified public plant if its no attributes have been modified.
- Added stylised notifications to reflect results of operations
- Added "Category" when creating and modifying plants
- Other minor UI fixes and improvements

API updates and changes (see [API documentation](https://documenter.getpostman.com/view/12627470/TVsxBRjD) for details):
- Plant Search endpoint now returns combined user + public plants result with deduplication.
- Plant Search results now include plant's Category.
- Introduced search selector "userplant" to Plant Search endpoint. Now it is possible to search public and user plants, and get separate (user/public) and combined results.
- Plant Details endpoint returns extra field "'user_plant': True" if resulting plant is user-plant.
- Added "Category" field when creating and modifying plants

Maintenance:
- Updated web framework and libraries to the secure and vulnerabilities free versions.

### release 2205 (25 May 2022):
Now all plant image requests are proxied/cached using CloudFlare servers across the globe so images are fast to download independently on your location on the planet.

### version 1.04 (20 July 2021)
Major UI update. Now Users can:
- Modify existing Public-Plants using "Modify" button in Browse DB.
- Add new Plants using "Add Plant" button in side Menu. Plant is cloned into User-Plant and visible in "My Plants" side menu.
- Modify own User-Plants via "My Plants" side menu.
- The only way to delete User-Plant at the moment is via API DELETE call. UI-based deletion will be available in next release.

The detailed documentation about UI Add/Modify operations is available in [Wiki](https://github.com/slaxor505/OpenPlantbook-client/wiki). 

### version 1.03 (26 December 2020)
Major update:
- Ability to add new and edit existing plants via API calls. (not UI yet)

Now user can update existing plant or create new one. 
There are 2 databases: user specific database (user's context) and main database (public).
- All modifications of plants (new, existing) are only visible for the user who have modified them. Later, moderator can merge these modifications into main public database.
- A modification of an existing plant creates a "shadow" or clone of the plant in the user context. 
- Once a plant has been updated, the user can only see this updated (shadow) version of the plant but not public version of it.
- Newly created plants are only available to the user who created them until a moderator merges them into a main database.
- It is not possible to create plant which already exists in a main DB. It can only be updated with API update call.
- New or updated plants can be deleted from user context.
- Once updated existing plant is deleted from user context (user's version of existing plant), the user can again retrieve a public version of the plant from main database.
  
### version 1.02
- Introduction of Plant images feature. api/v1/plant/detail/ endpoint returns Plant's image URL as image_url JSON string field.
- Web UI is generally available for guests. Guests can search Plant DB but to get API key and plants details Signing in is required.

### version 1.01
- Browse-DB feature in WebUI so it is possible to search plants available in DB.
- Small UI clean-ups

### version 1.0
Breaking changes in comparison with 1.0-RC:
- Removed api/v1/plant/detail/{id}/ endpoint
- Removed "id" from responses
- Now to get plant details use api/v1/plant/detail/{pid} endpoint.

## Open Plantbook API Release notes:

### April 2024
Introducing [OpenPlantbook Dotnet library](https://github.com/denxorz/OpenPlantbook-client-dotnet). 
This library adds support of OpenPlantbook API for DotNet apps.

### version 1.0
- Updated Postman collection:
    - built-in variables for easier use (See variables specific to the Collection)
    - "Get token" call now extracts and updates {{access_token}} value automatically (no need to copy/paste)
- Added Python client by @Olen (https://github.com/Olen). Thanks and Kudos! The client is a step for Home-assistant.io integration and this is why it is a bit overcomplicated.  

## Integrations
- [Open Plantbook Agent Skills](https://github.com/slaxor505/openplantbook-agent-skills) — AI agent skill for Claude Code, OpenAI Codex, OpenClaw and other [Agent Skills](https://agentskills.io/) tools. Search plants, read care data and manage user plants through the API.
- [home-assistant](https://www.home-assistant.io/) integration. [Plant Monitor component](https://github.com/Olen/homeassistant-plant) and [PlantCard](https://github.com/Olen/lovelace-flower-card) which leverage the component. Discussion of HASS forum [here](https://community.home-assistant.io/t/cloud-plant-db-with-api-for-plantcard/).

## Usage
The easiest way to get familiar with the API is the [interactive documentation](https://open.plantbook.io/api/docs/) on the Open Plantbook site. Open any endpoint, click **Try it out**, fill in parameters, and execute a live request. No need for API Credentials if you are logged in.

1. Log in at [open.plantbook.io](https://open.plantbook.io)
2. Open [Swagger UI](https://open.plantbook.io/api/docs/)
3. Explore endpoints grouped by category (Authentication, Plants, Sensor Data) and use **Try it out** to test calls directly.
 

### Examples
For up-to-date examples and schemas, see the [interactive API documentation](https://open.plantbook.io/api/docs/) or the [ReDoc reference](https://open.plantbook.io/api/redoc/).

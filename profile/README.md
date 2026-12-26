# Sceathweorc

We take [Smiduweorc](https://github.com/Smiduweorc) projects and fit them to
one specific API, database, framework or tool.

Smiduweorc makes the general version. Aphid and Dung Beetle build API
clients, Burying Beetle orders events, Firefly handles failures and Lacewing
checks tokens. A wrapper here is one of those set up for one target, like a
Strava client built on Dung Beetle or a Burying Beetle guard for one
provider's webhooks.

The target can also be a database or a framework. An Argia store for one
vector database counts, and so does Lacewing or Antlion plugged into
ElysiaJS.

## What constitutes a wrapper

For an API that means the endpoints, the auth
header, the paging and the error bodies + handling the minor weirdness that may come.
For a database it is the driver and the query dialect,
and for a framework it is the plugin API and the requestlifecycle.
Everything else belongs to the Smiduweorc project underneath.

Not included:
- Retries, timeouts and breakers. Use Firefly around the call.
- Caching. Use Repletes.
- Idempotency keys. Use mycocepurus-smithii.
- Fixes to the project underneath. Those go upstream to Smiduweorc and the
  wrapper picks them up in its next version.

A wrapper says which Smiduweorc project and version it was built from. It is
named `<target>-<insect>`, so `strava-dung-beetle` is a Strava client built
on Dung Beetle.

## Opinions

Same as [Smiduweorc's](https://github.com/Smiduweorc). It's the same people.

## Lore

Smiduweorc is roughly "smith's work" in Old English, and Sceathweorc is
"sheath work". The smith makes the blade and somebody else makes the thing
you carry it in.

Before this org existed the wrappers lived on a personal account, and some of
them still do. The site lists them: <https://sceathweorc.github.io/>.

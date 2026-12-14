---
status: accepted
date: 2026-12-14
decision-makers: maintainer
---

# A refused update is skipped in Home Assistant until it may pass

## Context and Problem Statement

When the gate refuses an update ([ADR-0042](0042-an-optional-gate-checks-marketplace-installs-before-they-load.md)),
the Marketplace puts back the version before. For Home Assistant the old version is installed and the new one is
available, so its update entity keeps offering it, in the update list and as a prompt to update. Each try is refused
again. The operator asked for Home Assistant to stop offering an update that Marketplace Guard refused, until someone
has looked at it.

The Marketplace keeps one update entity per installed repository. Its `release_url` names the repository
(`https://github.com/<owner>/<repo>/releases/tag/<version>`, or the repository's URL for an install from a commit;
`homeassistant/components/marketplace/update.py`, tag 2026.12.2). Home Assistant's update entities support the
actions `update.skip` and `update.clear_skipped`, and keep the skipped version across restarts. The gate's request
names the repository and the folder written, not the version being installed.

## Decision Drivers

* Home Assistant should not offer, again and again, an update that would be refused again.
* Only the refused version may be hidden: a newer one, which may be fine, must still be offered and checked.
* A version that Marketplace Guard would now allow must come back without the operator hunting for it.
* The gate stays the control. Skipping is a convenience; nothing about it may be needed for the protection.
* Nothing a component in Home Assistant writes may decide what Marketplace Guard allows
  ([ADR-0033](0033-what-steers-hacs-guard-lives-out-of-home-assistants-reach.md)).

## Considered Options

* Leave it: the notification explains the refusal, Home Assistant keeps offering the update.
* After a refusal, skip the offered version in the Marketplace's update entity when it is the refused version, and
  give it back when Marketplace Guard may decide differently.
* A repair issue raised by the gate inside Home Assistant, with a way to allow the version once from there.

## Decision Outcome

Chosen option: skip the refused version, and give it back.

* After the gate refused an update with a repository, `skip_refused_update()` reads Home Assistant's states and finds
  the update entity whose `release_url` names that repository. A device's firmware update may name a repository too, so
  when more than one entity names it, nothing is skipped. It calls `update.skip` only when the version offered
  (`latest_version`) is the version in the written content's `manifest.json` (a leading `v` and case ignored). It keeps
  the entity, repository, version, the names that count for the allowlist (the folder, and the repository when its
  name is trustworthy, [ADR-0031](0031-repository-names-count-only-from-home-assistants-records.md)) and Marketplace
  Guard's `code_sha256` under `_skipped_updates` in its state. Without
  an entity, without a version to compare (a dashboard card, a manifest without one) or with another version offered,
  nothing is skipped; the log says which.
* The refusal notification says that the version is skipped, when it is, and how to install it anyway.
* At each start, `offer_skipped_again()` calls `update.clear_skipped` for a kept skip when Marketplace Guard's code
  changed since (an update of the app) or one of the kept names is on the allowlist. It forgets a skip whose entity is
  gone or no longer skips that version (cleared by hand, or a newer version offered).

A repair issue would be the more visible place, but it has to be raised by the gate, which is published and updated
on its own ([ADR-0045](0045-the-gate-is-published-as-its-own-repository-for-the-marketplace-catalog.md)). Allowing a
version from inside Home Assistant would let a component that runs there allow itself, against ADR-0033. Both may
follow with their own decision; skipping does not exclude them.

### Consequences

* Good, because Home Assistant stops offering a refused update, and the operator is not led to try it again.
* Good, because a newer version is offered as usual, and a skipped one comes back by itself after an update of
  Marketplace Guard or with the allowlist.
* Good, because nothing depends on it for protection: a skip cleared by hand or by another component only offers the
  update again, and the gate checks it again.
* Bad, because Marketplace Guard now calls two actions in Home Assistant besides notifications and its sensor.
* Bad, because the repository is found through the format of an attribute of the Marketplace's entities. If Home
  Assistant changes it, nothing is skipped and the log says that no entity names the repository. The attribute does
  not say which integration an entity belongs to, so a repository that another update entity names as well is not
  skipped either.
* Bad, because a dashboard card has no version to compare in its folder, so its refused update is not skipped.
* Bad, because a skipped version is hidden from the update list until it is given back or cleared; the notification
  and the report say why.

### Confirmation

`TestRefusedUpdates` in `marketplace_guard/tests/test_marketplace_guard.py`: a refused update is skipped and the
notification says so; another offered version, a missing entity, two entities naming the repository, a missing version
and an unreadable state are not skipped; a refused new install is not skipped. A kept skip stays while nothing changed, is given back after a change of
Marketplace Guard's code or with the allowlist, is forgotten when it was cleared or replaced, and is kept when Home
Assistant cannot be asked; the start gives skips back and saves. The entity is found by the repository its
`release_url` names, also for a commit install, not for a repository whose name only begins the same. The version is
read from the manifest as a bounded string.

Accepted by the maintainer on 2026-12-14; implemented in pull request #58.

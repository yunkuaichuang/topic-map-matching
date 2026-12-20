---
name: topic-map-matching
description: Topic Map Content Matching
---

# Topic Map Content Matching

## Define the Entity

- Define the Entity as the single thing the site or project is about, in one sentence.

- List the Entity aliases and near neighbors, and write one line that separates the Entity from each neighbor.

- List what is out of scope for the Entity, so later steps can reject off-topic content instead of forcing it into a topic.

- Write the Central Search Intent as the main user need the Entity serves, in one sentence.

## Build the Topic Map

- List candidate topics that serve the Entity, each as one user need, not as one keyword.

- Evaluate each topic on relevance to the Entity, user demand, intent clarity, competition, content gap, and business value, then assign a priority tier.

- Drop topics that fail relevance or intent clarity, even if they have high search volume, because volume without need creates noise.

- Split each kept topic into need clusters, where one cluster equals one user need that one piece of content could satisfy.

- For each need cluster, list keywords and entities that express that need, plus exclusion words that look similar but belong to another need.

- Store the map as Entity, then Topic, then need cluster, then keywords and entities, with definition, exclusions, priority, and sources on each topic.

- Refresh the map on a 3 to 6 month cadence and audit monthly for drift and emerging topics.

## Match content to topics

- Normalize and dedupe incoming items before matching, so the same article does not get scored twice.

- Apply deterministic exclusions first, using the exclusion words from each topic, because exclusions are cheap and precise.

- Extract entities and evidence from title plus body, not title alone, because titles alone miss context and create false matches.

- Score each item against each need cluster with embedding zero-shot scoring, using the cluster description as the label.

- Assign an item to a topic only when its best need-cluster score clears that topic threshold, and allow multi-label assignment when an item serves more than one need.

- Send items that clear no threshold to an explicit Unassigned bucket, and review that bucket regularly, because it reveals missing topics and drift.

- Split fresh news from evergreen content when scoring, because news value and evergreen value follow different rules.

## Evaluate with a gold set

- Build a human-labelled gold set of 200 to 500 items, with each item assigned to its correct topics by a person.

- Measure per-topic precision and recall plus F1, and macro and micro averages across topics, on the gold set.

- Tune each topic threshold on its precision-recall curve, and favor precision for a curated front page, because a wrong item hurts trust more than a missing item.

- Inspect confusion pairs where two topics trade items, and fix them by sharpening definitions, exclusions, or need clusters.

- Track the Unassigned rate, because a rising rate signals drift or a missing topic.

## Apply it in your project

- Store the Topic Map in a versioned data file (for example `topics.json`), with each topic carrying definition, need clusters, keywords, exclusions, priority, and sources.

- Implement matching as a pipeline stage: normalize → exclusions → entity extraction → cluster scoring → threshold assignment → Unassigned bucket.

- Keep topic-assignment thresholds separate from any selection or ranking thresholds, so each can be tuned independently.

- Verify with a count of matched items per topic and a spot check of the Unassigned bucket before calling the change done.

## Alternatives for better results

- When no embedding model is available, use title plus body keyword evidence plus LLM classification as the scorer, and keep the same thresholds and Unassigned bucket.

- When no gold set exists yet, start with 100 hand-labelled items and grow the set as you review the Unassigned bucket.

- When a topic keeps confusing with another, split the need cluster instead of adding more keywords, because the confusion is about needs, not words.

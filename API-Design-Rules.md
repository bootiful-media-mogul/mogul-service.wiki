we're unfortunately doing the horrible dance of building a UI and a backend as separate artifacts. It's important to design the backend APIs sensibly so that it's clear what to do, and when, while building the UI. 

Here are some style rules:

 - there are some common patterns in methods, and should be named accordingly: create<X>, update<X>, delete<X>, etc.
 - use `Long` for all IDs in Java
 - use `Int`, not `Serializable`, for all IDs in GraphQL
 - all methods dealing with entities should take an id named after the entity that contains it, eg, episodeId, not just 'id'
 - all graphql controller methods should either return a concrete object or boolean
 - nest everything! got a segment for an episode for a podcast? name the methods and parameters dealing with it accordingly: `podcastEpisodeSegmentId`.
 - 
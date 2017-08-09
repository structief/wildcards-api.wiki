Wildcards API uses different models for different types of information.

For example, you have `stories`, containing `cards`, linked to a `topic` and tagged by `tags`. Got it? Let's go.

## Story
Story are like a news article. They have tags and a topic, a title, main image and a set of cards.

You can query these fields:
* **id**: ID of the story (type: `ID`)
* **title**: main title of story (type: `String`)
* **image**: path of main image (type: `String`)
* **tags**: array of tags to this story (type: `Array[String]`)
* **source**: source(s) of this piece of information (type: `Array[Source]`)
* **sourceUrl**: url of webpage for further reading of this article (type: `String`)
* **by**: author of this story (type: `Account`)
* **topic**: topic of the story (type: `Topic`)
* **cards**: cards linked to this story (type: `Array[Card]`)
* **amountOfCards**: amount of cards in this story, so you don't have to count 'm yourself (type: `Int`)
* **hasUpdates**: will return true if there are cards to this story that your device has not seen (type: `Boolean`)
* **created**: return the timestamp of creation (type: `Int`)
* **modified**: return the timestamp of last modification (type: `Int`)

## Cards
A card contains a bit of information linked to a story. Stories can be infinitely extended with cards, so users can stay up to date on the information linked to an event happening.

These fields are queryable:
* **id**: ID of the card (type: `ID`)
* **title**: title of the card (type: `String`)
* **image**: path of image for this card (type: `String`)
* **by**: account that created this card (type: `Account`)
* **story**: story to which this card is linked (type: `Story`)

## Topic
A topic. Used to label and filter stories.

These fields are queryable:
* **id**: ID of the topic (type: `ID`)
* **name**: name of the topic (type: `String`)
* **color**: color of this topic (type: `String`)
* **amountOfStories**: the amount of stories linked to this topic (type: `Int`)

## Tags
Tags, basically what you know of them. Used to tag stories.

All of the parameters below can be queried:
* **name**: the name of a tag (type: `String`)

..yes, that's all. What were you expecting? (If you really were expecting something else, feel free to create an "enhancement")

## Account
An account. Cool to query, but pretty useless in the app.
* **id**: id of the user (type: `ID`)
* **user**: it's the username (type: `String`)
* **name**: readable name of the user (type: `String`)
* **active**: is this user (sexually) active or not? (type: `Boolean`)
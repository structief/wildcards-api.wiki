# GraphQL
A little more about GraphQL. Invented by Facebook, it's a new idea of querying a server for data. More on this below.

## What is Graphql
A lot to explain right now. Have a look at <graphql.org>.

## Syntax
Syntax can be found at <graphql.org/learn/schema/>. 
Have a short explanation.

### Start
Start with 'query' or 'mutation', and then provide a function.

### Queries
If you see (...), it means you have to provide parameters. Everything after `:` is the response of this query.

#### stories(filter: StoryFilter, start: Int, limit: Int): [[Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story)]
You may provide one or more of the parameters:
```
filter: {
   "$OR": {...another StoryFilter...},
   "topic": ID! //The ID of a topic
   "tags": String or [String] //A single string or array of strings of tags that the story/stories should contain
}
```

```
start: Int //Offset of the list of stories
```

```
limit: Int //Limit the amount of stories you'll get
```

_Expect_: `null` or an array of [Stories](https://github.com/kliptonize/wildcards-api/wiki/Models#story)] here.

#### myFollowedStories: [[Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story)]
Get all the stories you are following
_Expect_: `null` or an array of [Stories](https://github.com/kliptonize/wildcards-api/wiki/Models#story).

#### story(id: ID!): [Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story)
Ask for one specific story

_Expect_: `null` or an array of [Stories](https://github.com/kliptonize/wildcards-api/wiki/Models#story).


#### topics: [[Topic](https://github.com/kliptonize/wildcards-api/wiki/Models#topic)]
Get a list of topics

_Expect_: `null` or an array of [Topics](https://github.com/kliptonize/wildcards-api/wiki/Models#topic)

#### tags: [[Tag](https://github.com/kliptonize/wildcards-api/wiki/Models#tags)]
Get an array of Tags, or well, strings..

_Expect_: `null` or an array of [Tags](https://github.com/kliptonize/wildcards-api/wiki/Models#tags)

### Mutations
#### followStory(id: ID!): [Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story)
Start following a story (it will appear in "myFollowedStories" and "feed")
```
mutation{
   followStory(
      id: "ID_OF_STORY"
   ), {
      ...Set
   }
}
```
_Expect_: `null`(with an error) or a [Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story).
#### unfollowStory(id: ID!): [Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story)
Unfollow a certain story, have it not appear in "myFollowedStories" and "feed" anymore
```
mutation{
   unfollowStory(
      id: "ID_OF_STORY"
   ), {
      ...Set
   }
}
```
_Expect_: `null`(with an error) or a [Story](https://github.com/kliptonize/wildcards-api/wiki/Models#story).

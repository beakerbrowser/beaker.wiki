"Social Sites" are dat-sites which broadcast content and follow other sites.

## Broadcasts

Content which should be visible to all audiences, and requires no context to be displayed. Broadcasts are conceptually similar to tweets.

#### Path structure

Files that match this pattern will be placed in the broadcast feed. Any other files will be ignored; related files (such as images or videos) can be placed in the broadcasts folder.

```
/broadcasts/{YYYY}/{MM}/{DD}/{type}-{HH}{MM}{SS}.json
```

Example path for "A comment posted at 4:30pm on March 3, 2017."

```
/broadcasts/2017/03/21/comment-163000.json
```

#### Formats and schemas

Format|Spec
------|----
json-ld|http://json-ld.org/

Type|Spec|Implemented Attributes
----|----|----------------------
comment|https://schema.org/Comment |text, image, video, audio

#### Example: Simple comment

```js
// /broadcasts/2017/03/21/comment-163000.json
{
  "@context": "http://schema.org",
  "@type": "Comment",
  "text": "Hello, world!"
}
```

#### Example: Share image

```js
// /broadcasts/2017/03/21/comment-163001.json
{
  "@context": "http://schema.org",
  "@type": "Comment",
  "text": "Check out my awesome cat!",
  "image": "./cat.jpeg"
}
```

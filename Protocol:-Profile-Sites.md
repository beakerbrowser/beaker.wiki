A "Profile Site" is a dat-site which

 1. represents a user (identity),
 2. broadcasts information (media feed), and
 3. and follows other profile sites (social relationships).

Profile Sites are used to identify users and create social feeds.

This page specifies the required file paths, formats, and schemas to conform to the Profile Site Protocol. Conformance allows feed applications to consume the target site and render their content correctly.

#### Notes

 - All linked assets (images, videos, etc) must be hosted on the site. Cross-origin embedding is not allowed.
 - Linked assets should only use absolute paths or absolute urls. Relative paths such as `./image.png` are not supported.

## Profile Data (Required)

The profile data of the site provides a name, short biography, and image.

#### Path

```
/profile.json
```

#### Format

Format|Spec
------|----
json-ld|http://json-ld.org/

#### Schema

Type|Spec|Implemented Attributes
----|----|----------------------
person|https://schema.org/Person |name, image, description, follows

#### Example

```js
// /profile.json
{
  "@context": "http://schema.org",
  "@type": "Person",
  "name": "Alice Roberts",
  "image": "/profile.jpg",
  "description": "Finally trying out this 'Dat' thing!",
  "follows": [
    {"url": "dat://.../", name: "Bob"},
    {"url": "dat://.../", name: "Carla"},
    {"url": "dat://.../", name: "Dan"}
  ]
}
```

## Broadcasts (Optional)

"Broadcasts" are content which should be visible to all audiences, and requires no context to be displayed. Broadcasts are conceptually similar to tweets.

A site may have many broadcasts.

#### Path

Files that match this pattern will be placed in the broadcast feed. Any other files will be ignored; related files (such as images or videos) can be placed in the broadcasts folder.

```
/broadcasts/{YYYY}/{MM}/{DD}/{type}-{HH}{MM}{SS}.json
```

Example path for "A comment posted at 4:30pm on March 3, 2017."

```
/broadcasts/2017/03/21/comment-163000.json
```

#### Format

Format|Spec
------|----
json-ld|http://json-ld.org/

#### Schema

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
  "image": "/pics/cat.jpeg"
}
```

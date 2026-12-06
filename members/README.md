# Group members

Members are listed in `_data/members.yml`; their photos are in this folder.

## Add a member

1. Upload a photo here ("Add file" → "Upload files"): square, roughly 400×400 px, JPG or PNG.
2. In `_data/members.yml`, copy an existing entry and edit it:

```yaml
Jane Doe:
  name: Jane Doe
  image: Jane Doe.jpg          # file name in members/; leave '' to use default.jpg
  personal_website: ''
  social_media:
    linkedin: ''
    twitter: ''
    github: ''
  bio: PhD student working on ...
  position: PhD Student        # shown under the name
  email: ''
```

## Former members

A member whose `position` is empty, or contains the word "former", is not shown in the group list.
Add them to `_data/alumni.yml` instead.

Keep `default.jpg`: it is the photo used when `image` is empty.

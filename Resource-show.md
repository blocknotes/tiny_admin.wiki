A resource show page expose the details of an item extracted using a [Repository](https://github.com/blocknotes/tiny_admin/wiki/Repository).

Here is an example (check the `show` key):

```yml
sections:
  - slug: posts
    name: Posts
    type: resource
    model: Post
    show:
      attributes:
        - id
        - title: downcase
        - description
        - field: author_id
          header: The author
          link_to: authors
          call: author, name
        - category: upcase
        - published
        - state: downcase
        - position: format, %f
        - created_at: strftime, %Y%m%d %H:%M
```
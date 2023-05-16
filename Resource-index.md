A resource index page expose a list of items extracted using a [Repository](https://github.com/blocknotes/tiny_admin/wiki/Repository).

Here is an example:

```yml
sections:
  - slug: posts
    name: Posts
    type: resource
    model: Post
    index:
      sort:
        - id DESC
      pagination: 10
      attributes:
        - id
        - title
        - field: author_id
          header: The author
          link_to: authors
          call: author, name
        - field: state
          method: upcase
          options: value_class
        - position: round, 1
        - created_at: strftime, %Y%m%d %H:%M
      filters:
        - title
        - field: state
          type: select
          values:
            - available
            - unavailable
            - arriving
        - published
        - author_id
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
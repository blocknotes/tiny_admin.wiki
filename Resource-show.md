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
      widgets:
        - Admin::PopularAuthorsWidget
```

## Show keys

- `attributes` (Array): list of fields to expose
- `widgets` (Array): list of widgets (as classes) to show at the bottom of the page

### attributes

Every element of the attributes array can be:

- a string with the field (ex. created_at)
- a hash with a single element: field: transform_method (es. first_name: upcase)
- a hash with more options, ex.

```yml
  - field: customer_id
    link_to: customers
```

The root component is loaded when the main route of the admin is opened.

A redirect to another section can be setup. Sample:

```yml
root:
  title: MyAdmin
  redirect: posts
```

The title is used as label in the navbar component.

Or you can define a specific View object. Sample:

```yml
root:
  title: MyAdmin
  page: RootPage
```

And then:

```rb
class RootPage < TinyAdmin::Views::DefaultLayout
  def template
    super do
      h1 { 'A test home page' }
      p { 'Some content...' }
    end
  end
end
```

Another option can be to define some widgets. Sample:

```yml
root:
  widgets:
    - PopularAuthorsWidget
    - LatestPostsWidget
```

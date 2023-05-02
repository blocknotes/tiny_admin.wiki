## Page

A page is presented using a View object.

Sample:

```yml
sections:
  - slug: stats
    name: Stats
    type: page
    page: StatsPage
```

Then define your view object page:

```rb
class Stats < TinyAdmin::Views::DefaultLayout
  def template
    super do
      h1 { 'Stats page' }
    end
  end

  def title
    'A stats page'
  end
end
```

## Content

A Content object is a like a Page but its content is defined directly in the configuration itself.

Sample:

```yml
sections:
  - slug: test-content
    name: Test content
    type: content
    content: >
      <h1>Test content!</h1>
      <p>Some test content</p>
```

## PageNotFound and RecordNotFound

You can customise also the page for missing pages (`PageNotFound`) and the page for missing records (`RecordNotFound`) using your own View objects.

Sample:

```yml
page_not_found: PageNotFound
record_not_found: RecordNotFound
```

And then:

```rb
class PageNotFound < TinyAdmin::Views::DefaultLayout
  def template
    super do
      h1 { 'Page not found!' }
    end
  end
end

class RecordNotFound < TinyAdmin::Views::DefaultLayout
  def template
    super do
      h1 { 'Record not found!' }
    end
  end
end
```
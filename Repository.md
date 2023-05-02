## ActiveRecordRepository

ActiveRecord component to prepare the queries for resources' actions.

Sample:

```yml
# Change the repository globally:
repository: TinyAdmin::Plugins::ActiveRecordRepository
```

Or locally in a resource section:

```yml
sections:
  - slug: posts
    name: Posts
    type: resource
    model: Post
    repository: MyRepository
```

Then define your repository:

```rb
class MyRepository < TinyAdmin::Plugins::ActiveRecordRepository
  # override specific methods
  def collection
    model.some_nice_scope
  end

  def show_title(record)
    "MyModel #{record.name}"
  end
end
```

If you prefer you can create your own Repository, I would suggest to inherit from `TinyAdmin::Plugins::BaseRepository` in that case.
Take a look at the _sample_features_app_ in the _extra_ folder for a complete example of a custom repository.

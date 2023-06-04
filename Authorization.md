Authorization is provided setting the option `authorization_class` to a class that inherits from the Authorization and that overrides the `allowed?` class method:

```yml
authorization_class: Admin::Perms
```

While the Perms class could be like this:

```rb
module Admin
  class Perms < TinyAdmin::Plugins::Authorization
    class << self
      def allowed?(user, action, param = nil)
        return false if action == :page && param == 'stats'

        true
      end
    end
  end
end
```

# Dynamic data bindings

There are two use cases for dynamic data bindings:

- You always interpolate the same string, this can be done more elegant with dynamic data bindings.
- You want x18n to evaluate up the interpolation / plural value each time the translations are updated / the language changes. This is useful when working with adapters.

So here's how it works:

X18n globally evaluates everything between `${` and `}` when looking up translations, interpolations and plurals.

```js
window.user = { name: 'John' }

x18n.register('de', {
	greeting: 'Hello ${user.name}'
});

t('greeting'); // 'Hello John'

window.user.name = 'Michael';
t('greeting'); // 'Hello Michael'
```

## Disabling dynamic data bindings

Dynamic data bindings are a template engine like feature, and they might conflict with your template engine. That's why you can easily disable them:

```js
x18n.dynamicBindings = false;
```
### Actions

To listen to your hooks, you attach listeners.

For example if you wanted to hook in to the above hook, you could do:

```php
$eventy->addAction('my.hook', function($what) {
    echo 'You are '. $what;
}, 20, 1);
```

The first parameter is the name of the hook. The second would be a callback. This could be a Closure, an array callback (`[$object, 'method']`) or a globally registered function `function_name`. The third argument is the priority of the hook. The lower the number, the earlier the execution. The fourth parameter specifies the number of arguments your listener accepts.

You can then run actions:

```php
$eventy->runAction('my.hook', 'awesome');
```

Again the first argument must be the name of the hook. All subsequent parameters are sent to the action as parameters. These can be anything you'd like. For example you might want to tell the listeners that this is attached to a certain model. Then you would pass this as one of the arguments.

### Filters

Filters work in much the same way as actions and have the exact same build-up as actions. The most significant difference is that filters always return their value.

This is how you add a listener to this filter:

```php
$eventy->addFilter('my.hook', function($what) {
    $what = 'not '. $what;
    return $what;
}, 20, 1);
```

The filter would now return `'not awesome'`. Neat!

You could use this in conjunction with the previous hook:

```php
$eventy->addAction('my.hook', function($what) {
    $what = $eventy->runFilter('my.hook', 'awesome');
    echo 'You are '. $what;
});
```

You can then run filters:

```php
$value = $eventy->runFilter('my.hook', 'awesome');
```

If no listeners are attached to this hook, the filter would simply return `'awesome'`.
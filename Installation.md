### Requirements

EventyClassic requires *PHP 5.4.0* or higher.

### Using Composer

The reccomended way to install EventyClassic is with [Composer](https://getcomposer.org/), dependency manager for PHP.

```bash
composer require filips123/eventy
```

You would only need to include autoloader and namespace in your script.

```php
<?php

use EventyClassic\Events as Eventy;

require 'vendor/autoload.php';

$eventy = new Eventy;
```

Ideally, class instance should be placed to dependency injection service.

### Manually Installation

Alternatively, you could download files from GitHub and then manually include them in your script.

You whould need to include all files and namespace in your script.

```php
<?php

use EventyClassic\Events as Eventy;

require 'src/Events.php';
require 'src/Event.php';
require 'src/Action.php';
require 'src/Filter.php';

$eventy = new Eventy;
```

Ideally, class instance should be placed to dependency injection service.
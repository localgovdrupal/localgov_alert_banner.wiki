Localgov alert banner block will use the new alert banner manager service starting in 1.8.0.

If any blocks extend the above, they should be updated to the new signature.

```php
public function __construct(array $configuration, $plugin_id, $plugin_definition, EntityTypeManagerInterface $entity_type_manager, AlertBannerManagerInterface $alert_banner_manager) {
```

If calling this from a block which extends the alert banner block, this would be:
before
```php
parent::__contruct($configuration, $plugin_id, $plugin_definition, $entity_type_manager, $current_user, $entity_repository);
```

after
```php
parent::__contruct($configuration, $plugin_id, $plugin_definition, $entity_type_manager, $alert_banner_manager);
```

Calling __construct() without the alert banner manager is deprecated in 1.8.0 and removed in 2.0.0.
Alongside this, calling __construct() with current user and entity repository is also removed.

before
```php
return new static(
  $configuration,
  $plugin_id,
  $plugin_definition,
  $container->get('entity_type.manager'),
  $container->get('current_user'),
  $container->get('entity.repository'),
);
```

after
```php
return new static(
  $configuration,
  $plugin_id,
  $plugin_definition,
  $container->get('entity_type.manager'),
  $container->get('localgov_alert_banner.manager'),
);
```
Steps for running migrations for dgreat:

1. Freeze content on myUSF (prod)
2. Sync DB and Files to TEST
3. Scrape content from TEST
4. Massage csv file containing node data
5. Pull dgreat DEV DB to local to prepare for migrations
6. Run `lando composer install`
7. Enable devel_generate module
8. Delete nodes: `lando drush genc --kill --types=event 0 0`
9. If favorite_links don't delete, try rolling back the migration: `lando drush migrate-rollback upgrade_d7_node_favorite_link`
10. If that doesn't work:
```
Comment out this code from Drupal\Core\Entity\EntityStorageBase.php (temporarily):
//    $entity_class::preDelete($this, $keyed_entities);
//    foreach ($keyed_entities as $entity) {
//      $this->invokeHook('predelete', $entity);
//    }
```
10. If that doesn't work, install the delete_all module and run: `lando drush delete-all-delete-content`
8. Run migrations:

* `lando drush mim --group=insert_group --feedback="1 seconds"`
* `lando drush mim --group=users --feedback="1 seconds"`
* `lando drush mim --group=nodes --feedback="1 seconds"`
* `lando drush mim body_to_paragraph --feedback="1 seconds"`
* `lando drush mim pages --feedback="1 seconds"`
* `lando drush mim --group=dgreat --feedback="1 seconds"`

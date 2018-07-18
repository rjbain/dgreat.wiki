Steps for running migrations for dgreat:

1. Before content freeze, delete content from dev-dgreat. Enable delete_all mod, then run `drush delete-all-delete-content` 

Also, users... Try `delete-all-delete-users`. If that doesn't work (PsyShell):

`$users = \Drupal::entityQuery('user')->condition('uid', 1, '!=')->condition('uid', 0, '!=')->execute();`

`user_delete_multiple(array_keys($users));`

2. After content freeze, sync DB and Files to TEST. Make all private spaces public.
3. Export url aliases from TEST and then scrape content
4. Massage csv file containing node data
5. Pull dgreat DEV DB to local to prepare for migrations. Add csv file to /sites/default/files (update file name in ymls)
6. Run `lando composer install`. If there are missing core files: `rm -fr web/core/`, then `lando composer install` again.
7. Rollback any migrations you find. Then enable `devel_generate` module
8. Enable `devel_generate`, delete nodes that are still around: 
* `lando drush genc --kill --types=event 0 0`
* `lando drush genc --kill --types=page 0 0`
* `lando drush genc --kill --types=twitter 0 0`
* `lando drush genc --kill --types=instagram 0 0`
* `lando drush genc --kill --types=announcement 0 0`
* `lando drush genc --kill --types=article 0 0`
* `lando drush genc --kill --types=event_search 0 0`
* `lando drush genc --kill --types=hero_image 0 0`
* `lando drush genc --kill --types=news 0 0`
* `lando drush genc --kill --types=usf_service 0 0`
* `lando drush genc --kill --types=webform 0 0`
* `lando drush genc --kill --types=favorite_link 0 0`

9. If favorite_links don't delete, try rolling back the migration: `lando drush migrate-rollback upgrade_d7_node_favorite_link`
10. If that doesn't work:
```
Comment out this code from Drupal\Core\Entity\EntityStorageBase.php (temporarily) then run rollback again:
//    $entity_class::preDelete($this, $keyed_entities);
//    foreach ($keyed_entities as $entity) {
//      $this->invokeHook('predelete', $entity);
//    }
```
10. If that doesn't work, install the delete_all module and run: `lando drush delete-all-delete-content`
11. Reset the index on the node table 
`lando mysql`
`use pantheon;`
`ALTER TABLE node AUTO_INCREMENT = 1;`
12. Pull the usfi db to local, make sure it's running in lando: `https://usfi.lndo.site:444/`
13. Disable devel (trying to avoid test accounts being created). Enable the `aap_user_delete` module on usfi and delete users who haven't logged in during the previous year: 
`https://usfi.lndo.site:444/admin/config/system/user-delete`
14. If user 0 gets deleted, run these two drush commands:

`lando drush -u 1 sql-query "INSERT INTO users (name, pass, mail, theme, signature, language, init, timezone) VALUES ('', '', '', '', '', '', '', '')"`

`lando drush -u 1 sql-query "UPDATE users SET uid = 0 WHERE name = ''"`

Then delete users from the D8 db (may need to enable `devel_generate`): `/admin/config/development/generate/user`. Or pull down db from TEST. 

15. Run migrations:

* `lando drush mim --group=insert_group --feedback="1 seconds"`
* Rollback the spaces `lando drush migrate-rollback upgrade_d7_node_oa_space`
* `lando drush mim --group=users --feedback="1 seconds"` can add `--limit=100` if testing
* `lando drush mim body_to_paragraph --feedback="1 seconds"`
* `lando drush mim pages --feedback="1 seconds" --force`
* `lando drush mim --group=dgreat --feedback="1 seconds" --force`
* `lando drush mim --group=nodes --feedback="1 seconds"`
* `lando drush mim --group=dgreat_files --feedback="1 seconds"`

16. If a migration won't run because it's "importing", `lando drush mrs upgrade_d7_user` (for example) to reset
17. If a migration isn't found, try (repeatedly) restarting lando and clearing cache. Also try waking up the sites by clicking around
18. Delete old users (around 2,9493): `https://usfi.lndo.site:444/admin/config/system/user-delete`
19. Delete all images from DB: `DELETE FROM file_managed WHERE file_managed.filemime LIKE 'image%';`
20. Delete all images from the file system: First test: `find . -name "*.png" -type f` then `find . -name "*.png" -type f -delete `. Repeat with *.jpg, *.gif, *.jpeg, *.pkg, *.JPG, *.JPEG. 
21. Export the files (first create vars: export ENV=pr-tandem4 && export SITE=41cad7fe-472d-43a9-a470-d391b9622376):

`rsync -rLvz --size-only --ipv4 --progress -e 'ssh -p 2222' ./files/. --temp-dir=~/tmp/ $ENV.$SITE@appserver.$ENV.$SITE.drush.in:files/` 

22. Map roles to groups, e.g. `/group/4523/edit`
and database: `lando db-export` then upload it to it's destination
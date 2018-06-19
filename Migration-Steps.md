Steps for running migrations for dgreat:

1. Freeze content on myUSF (prod)
2. Sync DB and Files to TEST
3. Scrape content from TEST
4. Massage csv file containing node data
5. Pull dgreat DEV DB to local to prepare for migrations
6. Run `lando composer install`
7. Run migrations:

* `lando drush mim --group=insert_group --feedback="1 seconds"`
* `lando drush mim --group=users --feedback="1 seconds"`
* `lando drush mim --group=nodes --feedback="1 seconds"`
* `lando drush mim body_to_paragraph --feedback="1 seconds"`
* `lando drush mim pages --feedback="1 seconds"`
* `lando drush mim --group=dgreat --feedback="1 seconds"`

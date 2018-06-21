The USF site makes use of the [composer patches project](https://github.com/cweagans/composer-patches) to make patching core and/or contributed code extremely easy. To apply a patch, enter it into the `/composer.patches.json` file as so:

```json
{
  "patches": {
    "vendor/package": {
      "http://issuelink description of issue": "http://url/to/raw/patchfile.patch"
    }
  }
}
```
And then run `composer update`. Watch the output, you should see your patch applied. If you aren't sure, go check the file to ensure it includes the code changes you expect. Code will continue to be automatically patched for as long as the patch is valid on every composer install/update. See the existing patches in the file for more clues.
In addition to the main plugin file, Query Monitor includes a file named `db.php` which gets symlinked into your `wp-content` directory when the plugin is activated. This file is called a WordPress dropin plugin and it allows Query Monitor to do a few clever things such as logging the query result and full stack trace for all database queries.

## When Query Monitor is unable to symlink its db.php file into place

Occasionally PHP won't have the correct permissions to put this symlink in place. Query Monitor will still work fine in this situation but you won't see extended information that makes Query Monitor _much_ more useful.

The `QM_DB_SYMLINK` constant is also available (since version 3.6.7) for disabling the creation of this symlink upon activation. If this constant is set to boolean `false`, for example in your `wp-config.php` file, then the symlink won't be created.

In this situation you can create the symlink manually using one of the methods below.

### Using WP-CLI

Query Monitor (version 3.6 and above) includes a [WP-CLI](https://wp-cli.org/) command for putting the symlink into place:

```
wp qm enable
```

### Using the command line

If you don't have access to WP-CLI you can run a command to create the symlink manually:

macOS / Linux:

```
ln -s /path/to/wordpress/wp-content/plugins/query-monitor/wp-content/db.php /path/to/wordpress/wp-content/db.php
```

Windows (requires administrator privileges):

```
mklink C:\path\to\wordpress\wp-content\db.php C:\path\to\wordpress\wp-content\plugins\query-monitor\wp-content\db.php
```

### Relaxing the file permissions

Relax the file permissions on the `wp-content` directory and then de-activate and re-activate Query Monitor and it'll attempt to create the symlink again.

### Via your hosting control panel

If you're unable to do any of the above, or your host prevents the creation of symlinks via PHP, you should be able to use your web hosting control panel (such as Plesk or cPanel) to create the symlink. Contact your web host if you're unsure.

## When an existing db.php file is already in place

The `db.php` file will sometimes conflict with another plugin that also uses a `db.php` file. Such plugins include:

* W3 Total Cache
* LudicrousDB
* HyperDB

**There is nothing that can be done about this**. This a WordPress core limitation due to the fact that the dropin plugin file must be called `db.php` and placed in the `wp-content` directory, and only one can exist there.
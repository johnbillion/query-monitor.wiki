Query Monitor includes a file called `db.php` in the `wp-content` directory of the plugin. When the plugin is activated, this file gets symlinked to the `WP_CONTENT_DIR` directory. When in place, this file allows Query Monitor to do a few clever things such as logging the query result and full stack trace for all database queries.

Occasionally PHP won't have the correct permissions to put this symlink in place. Query Monitor will still work fine in this situation, but you won't see some of the extended information (such as the query result and component) that makes Query Monitor much more useful.

You can manually create the symlink by running the following command:

Linux / OS X:

`ln -s /path/to/wordpress/wp-content/plugins/query-monitor/wp-content/db.php /path/to/wordpress/wp-content/db.php`

Windows (requires administrator privileges):

`mklink C:\path\to\wordpress\wp-content\db.php C:\path\to\wordpress\wp-content\plugins\query-monitor\wp-content\db.php`

Alternatively, you can relax the file permissions on the `WP_CONTENT_DIR` directory and then de-activate and re-activate the plugin and it'll attempt to create the symlink again.

**Note**

db.php symlink will sometimes conflict with other plugins (w3 total-cache notably) using also a db.php file. **There is nothing that can be done at this time**, it is a Wordpress limitation. the file *must be called** db.php and placed in wp-content, and only one can exists there.

Query monitor is usable without db.php
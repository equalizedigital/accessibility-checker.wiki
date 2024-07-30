The plugin includes a few handy WP-CLI commands inside of it for getting access to the Accessibility Checker stats about posts or the site.

There are currently 3 commands. All that commands are subcommands of `accessibility-checker` root.

* `wp accessibility-checker get-stats {{post_id}}`
* `wp accessibility-checker delete-stats {{post_id}}`
* `wp accessibility-checker get-site-stats`

## The `get-stats` command

This command is used to get the Accessibility Checker stats about a specific post/page. If the post_id passed exists and has stats then they will be returned as a JSON-formatted string of results.

```bash
wp accessibility-checker get-stats 911 --stat='errors,warnings'
```

![Screenshot from 2024-07-17 13-16-11](https://github.com/user-attachments/assets/41b37f9f-01f3-4764-8662-dbb3abd8b593)

### Filtering the results with `--stat`

You can filter the returned results by any of the valid keys exposed in the command. Pass them as a list the flag, for example to get errors and warnings only use `--stat="errors,warnings"`.

```bash
wp accessibility-checker get-stats 911 --stat='errors,warnings'
```

![Screenshot from 2024-07-17 13-17-26](https://github.com/user-attachments/assets/c725d01d-1db2-439d-876d-44f67eb4c46d)

## The `delete-stats` command.

This command is used to delete the Accessibility Checker stats about a specific post/page. If the post_id passed exist then it will clear the stats from it. Once stats are deleted they can't be restored, you have to scan the post again to generate new scan results.

```bash
wp accessibility-checker delete-stats 911
```

![Screenshot from 2024-07-17 13-22-07](https://github.com/user-attachments/assets/cf1d1141-2ec2-4644-9b77-780487c73637)

## The `get-site-stats` command.

This command gets the Accessibility Checker stats for the entire site. It returns a JSON-formatted string. This data is not directly exposed in the plugin UI at the moment so it may be the most useful command for site owners or maintainers since it collates and displays data not otherwise visible as a group.

```bash
wp accessibility-checker get-site-stats
```

![Screenshot from 2024-07-17 15-30-44](https://github.com/user-attachments/assets/4b43496e-5ce3-4d31-928f-af09c4f33c17)

### Filtering the result with `--stat`

You can filter the results to show only the keys you are interested in with the `--stat` command.

```bash
wp accessibility-checker get-site-stats --stat="cached_at_formatted,distinct_errors,distinct_warnings,contrast_errors"
```

![Screenshot from 2024-07-17 15-32-49](https://github.com/user-attachments/assets/96a11c1b-817d-48a2-86ba-943bc309a7d5)

### Ensuring you get the latest stats after changes with `--clear-cache`

If you make changes to the site and need to check the latest numbers there may be times where you see cached data rather than latest. The command returns a value to show the last cache time and you can clear the cache with the `--clear-cache` flag, noticing the time change.

```bash
wp accessibility-checker get-site-stats --stat="cached_at_formatted,distinct_errors,distinct_warnings,contrast_errors" --clear-cache
```

![Screenshot from 2024-07-17 15-32-58](https://github.com/user-attachments/assets/3f5e7def-6a59-4882-85fa-8ff96f38fba2)

## Parsing the stats programatically.

If you need to integrate stats to your dashboard in some way then you can programatically parse the command results.

Using PHP you can pass the output through code like this to get a PHP array where `$stats` is the output captured from running the command:

```php
$stats_array = json_decode(
	html_entity_decode(
		str_replace( 'Success: ', '', $stats )
	),
	true
);
```

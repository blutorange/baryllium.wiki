We use [Doctrine caches](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/caching.html) to avoid accessing local files as much as possible.

# Plates templates

[Plates](http://platesphp.com/) renders templates via the `include` directive, which is already cached by your favorite PHP opcode cacher.

# Doctrine (query, metadata, results)

By default, `Setup::createAnnotationMetadataConfiguration` already sets up the appropriate caches. It may be a good idea to pass our cache to doctrine, however, to avoid having to create the cache twice.

# Configuration file

The configuration file `private/config/phinx.yml` (note to self: rename this) is now cached to prevent disk access issues when multiple users request a page simultaneously.

# Development

For development, caching means you won't get to see the latest changes immediately. For this reason, caching is disabled when setting the mode in `private/config/phinx.yml` to `production` or `testing`.

Note that when you are in production mode and switch back to devleopment, the software will not notice this change immediately as it is still using the cached configuration files that specifies the mode as `production`. There is a simple script `private/script/clearCache.php` you can run once to, well guess, clear the cache.
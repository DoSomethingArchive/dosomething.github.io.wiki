- Template files are in `_layout` (except the homepage template, which is located at `/index.html` - slightly confusing I know :neckbeard:)
- Compiled CSS is pulled in from [DS Neue](http://neue.dosomething.org) located at `/ds-neue/` and blog specific style overrides are made in `/blog.scss`.
- Sitewide variables and Jekyll settings are contained in `_config.yml`. Note that changes to `_config.yml` won't be picked up by jekyll serve, you'll need to kill the process and re-run it.

When you're done, open a PR and assign [Dave](http://www.github.com/dfurnes/) and [Barry](http://www.github.com/barryclark) for review.
The [Hub](http://github.com/18f/hub) team is interested in using Federalist to host and deploy the hub while facilitating content editing by people who aren't familiar with `git` or markdown.

Here are some of the initial ideas that came from our first conversation:

1. A new type of block for writing liquid templates

Here are some of the features that seem like they would be necessary before they could use Federalist:

1. Updating of `git submodules`, because right now the private information for the hub is stored in a private, distinct git repository
2. Custom build steps, such as on pre or post commit hooks to handle compilation of CSS
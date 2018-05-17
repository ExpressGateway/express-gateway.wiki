Express Gateway's Release Process is almost completely automated.

In order to trigger it, just publish a tag to Github (you can generate it by simply doing `npm version (major|minor|patch)` and then `git push --follow-tags`.

Once that is done, CircleCI will detect the new tag and, once tests are passing for all the jobs, it will:

1. Publish the new package to NPM
2. Build all the Docker Images and push them to DockerHub.

Once that's done, make sure to create a new Release on Github, publishing a meaningful Changelog.

The new release will trigger another automatism, this time managed by our Zapier account, that will

1. Take the release notes and send them to our mailing list — discuss at express minus gateway dot io.
2. Take the release notes and send them to Gitter as a message.
3. Inform our lovely and huge marketing team (just 1 person so far) of the new version, so they can react accordingly.

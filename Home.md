Welcome to the gatsby-doc-site wiki!

The new Gatsby Docs site uses MDX to support more interactive documentation that uses JavaScript-based components. This implementation contains little to no content. You need to define the local and remote locations for your content repository using the following variables in the ENV file:

* **LOCAL_PROJECT_DIRECTORY**—Use an absolute path the the local content repository.
* **GITHUB_REPOSITORY**—Use this URL for the _Edit in Github_ link.
* **GITHUB_REPOSITORY_BRANCH**—Use this branch for the _Edit in Github_ link.
* **REMOTE_REPOSITORY**—Clone this repository for the Production build.
* **REMOTE_REPOSITORY_BRANCH**—Use this branch, typically the `master` branch, for the Production build.

The development build process connects to your local project directory and creates symlinks to the `data` and `markdown` files and stores them in the `src/external` directory. While it is serving the site using the symlinked files, you can continue to work in your local project directory.

The production build process connects to your remote content repository and builds static site files in the `public` directory to use for serving the site.

Clone the [gatsby-doc-site repository][repo] and follow the instructions in the `README.md` file.

## Yarn commands

This site uses the Yarn package manager. The following Yarn commands call a script in the `package.json` file that can assist with your site development:

| Command         | Description                                                                               |
| --------------- | ----------------------------------------------------------------------------------------- |
| `yarn clean`    | Removes build artifacts and stale data                                                    |
| `yarn develop`  | Launches a preview of the local content repository defined in the ENV file                |
| `yarn prettier` | Automatically corrects the formatting of JS, JSX, MD, and MDX files                       |
| `yarn test`     | Checks the formatting of JS, JSX, MD, and MDX files and lists files that are in violation |
| `yarn build`    | Builds static site files based on the remote content repository defined in the ENV file   |
| `yarn serve`    | Launches the Production site using the static site files                                  |

<!-- link definitions -->

[repo]: https://github.com/jcalcaben/gatsby-doc-site

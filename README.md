## Repository Contents
This repository only contains the files used to generate a static website using [MkDocs](https://www.mkdocs.org/) with the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme and host it with GitHub Pages. Below is a summary of the architecture of the file system and its contents:



### Generic GitHub Files

- `.github/workflows/` - Contains workflow file for the repository's actions
    - `*.yml`
- `.gitignore` - Specifies intentionally untracked files to ignore
- `.gitmodules` Configures the URLs and file paths of any submodules, which are repositories nested within the repository *(see below)*
- `LICENSE.md` - Generic descriptor for the repository's licensing
- `README.md` - Generic descriptor for the repository and its contents



### MkDocs Files

- `docs/` - Contains the website content
    - `stylesheet/` - Contains stylesheet to customize the appearance of the website
    - `javascript/` - Contains Javascript files to customize the website
    - `favicon.ico` - Image used for the website's favicon (icon shown in broswer tab)
- `overrides/` - Contains files used to override the existing theme structure
- `mkdocs.yml` - Configuration file for building a website with the MkDocs Material theme
- `requirements.txt` - Manifest of the Python packages required to build the website



## Instructions
This is a brief summary of how to utilize this repository, when updating the content of the website:


1. Clone the repository
1. Install all the Python packages:

    ```sh
    python -m pip install -r requirements.txt
    ```


> [!IMPORTANT]
> Users will need to install Python 3 on their computer before they can install the required Python packages.




### Serve Locally
To build and serve the website locally on your computer, run the `mkdocs serve` command. This allows users to preview their changes before commiting them. See the [MkDocs serve documentation](https://www.mkdocs.org/user-guide/cli/#mkdocs-serve) for options such as changing the address or port.


```sh
mkdocs serve
```


> [!INFO]
> By default, the site is available at <http://127.0.0.1:8000/>.



### Deploy Website
A GitHub action is used to update, build, and deploy the website to GitHub Pages.

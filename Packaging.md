Firefox Add-ons expects a zip file with all the contents of your extension in the root of the zip file.

I use the following bash script to create the zip file for validation.
```bash
#!/bin/bash

zip firefox-add-custom-search-engines.zip -@ < out.txt

```

### Out.txt
Out.txt is a plain text file containing all the file paths of the extension files within my extension repository.
```
.github/FUNDING.yml
background.js
LICENSE
options.html
README.md
docs/images/add-search-engine.png
docs/images/install-screen.png
docs/images/settings-screen.png
docs/images/edit-search-engine-modal.png
docs/images/search-preview.png
manifest.json
options.js
popup.html
search.html
icons/icon-16.png
icons/icon-48.png
icons/icon.svg
icons/search-glass.svg
icons/icon-32.png
icons/icon-96.png
icons/search-glass-512.png
opensearch-template.js
popup.js
search.js
```

Any file that doesn't need to be packaged is not included in `out.txt`.

### Packaging process
- Create the zip using `./package.sh`.
- For a new add-on, go to the [submit page](https://addons.mozilla.org/en-US/developers/addon/submit/distribution).
- Select your distribution method and click "Continue".
- Select the zip file you created using `package.sh` and click "Continue".
- Follow the instructions and add all the details to describe your add-on etc.
- Wait for approval.
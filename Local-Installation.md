# Overview
If you would like to install the extension manually to get features faster, you can follow the instructions found below. Please keep in mind that manual installation will not automatically install any updates, those will have to be installed using the instructions found [`below`](#updating). The process outlined here is for manual installation through the `main` branch. If you're looking for beta features, please follow the manual install instructions found below and them move on to the instructions found in the [`beta`](#beta-features) section.

`WARNING:` Although you are free to install manually for faster updates, the recommended method of install is through the [`Chrome Web Store`](https://chrome.google.com/webstore/detail/gh-plagiarism-check/fbnkdiommanmaggjbppgecgpekigaceb/reviews) UNLESS you would like to contribute to/fork the project. Manual installs might have unresolved bugs not present in the releases published to the [`Chrome Web Store`](https://chrome.google.com/webstore/detail/gh-plagiarism-check/fbnkdiommanmaggjbppgecgpekigaceb/reviews).

## Instructions

1. Navigate to the Chrome Extensions Page [(`chrome://extensions/`)](chrome://extensions/) and hit the "Developer mode" toggle on the top right

<img src="https://raw.githubusercontent.com/teamjuli0/gh-plagiarism/main/images/step-1.png" style="width:650px; margin-left: 20px;" alt="step 1 img" />
<br>
<br>

2. To download the chrome extension manually, open a terminal and use the following bash command:

   ` Windows:`

   ```
   cd ~ && git clone https://github.com/teamjuli0/gh-plagiarism.git && cd ~/gh-plagiarism && npm run install-main && explorer .
   ```

   `Mac:`

   ```
   cd ~ && git clone https://github.com/teamjuli0/gh-plagiarism.git && cd ~/gh-plagiarism && npm run install-main && open .
   ```

   `Linux:`

   ```
   cd ~ &&  git clone https://github.com/teamjuli0/gh-plagiarism.git && cd ~/gh-plagiarism && npm run install-main && xdg-open .
   ```

3) After download finishes and with the Chrome Extensions tab open, drag the `build` folder into the Chrome Extensions tab on the browser.
4) For ease-of-use, I recommend clicking on the puzzle piece on the top right, finding the "Gh Plagiarism Check" extension, and clicking the pin to pin it with your favorite extensions.

<img src="https://raw.githubusercontent.com/teamjuli0/gh-plagiarism/main/images/step-2.png" style="width:650px; margin-left: 20px;" alt="step 2 img" />
<br>
<br>

## Beta Features

For Beta Features, please run the following command after [`installation`](#method-2-manual-install). Updates will be installed the same way as the non-beta install:

```
cd ~/gh-plagiarism && npm run install-dev
```

## Updating

If you installed the extension manually, you can update to the latest version by using the following command:

```
cd ~/gh-plagiarism && npm run update
```

## Uninstall

Uninstalling this extension can be done with 2 easy steps

1. Remove the chrome extension just as you would with any other extension

2. Run the following command to remove all of the extension files from your computer

   Windows:

   ```
   cd ~/ && rm -r ./gh-plagiarism
   ```

   Mac or Linux:

   ```
   cd ~/ && sudo rm -r ./gh-plagiarism
   ```

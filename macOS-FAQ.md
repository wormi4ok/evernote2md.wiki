### command not found: evernote2md

If you downloaded the app manually and saved it to a custom directory (like `~/Downloads`), to run `evernote2md` in this directory, you may need to append `./` in front the app name. 

Like this:

```bash
cd ~/Downloads
./evernote2md my_export.enex notes
```

To avoid this problem, install `evernote2md` using [homebrew](https://formulae.brew.sh/formula/evernote2md).

### developer cannot be verified

On macOS Catalina or higher, you may get a warning when you try to run the program:

> "evernote2md" cannot be opened because the developer cannot be verified

<img width="532" alt="not_verified" src="https://user-images.githubusercontent.com/282550/86537995-693a9a00-bef3-11ea-85f1-9e0455496eff.png">

Run the following command to remove all extended attributes macOS created for the downloaded file:

```bash
xattr -c evernote2md
```

You will not get any warnings after this operation. Despite the fact that they actually cannot verify the developer, the code is open-source and malware-free.
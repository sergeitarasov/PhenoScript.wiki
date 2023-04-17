# Install  Phenoscript VS Code extension

The Phenoscript VS Code extension provides syntax highlighting and snippets for writing Phenoscript code. To install it:

1. Open VS Code and click on the Extensions icon in the left-hand sidebar (or press Ctrl+Shift+X on Windows or Cmd+Shift+X on Mac).
2. In the search bar at the top of the Extensions panel, type in the name of the extension 'Phenoscript'.
3. From the list of search results, click on the 'Phenoscript' extension.
4. Click the "Install" button on the extension's page.
5. Wait for the installation to complete. This may take a few moments.
6. Once the installation is complete, the extension will be enabled in VS Code and you can start using it. Note, you may need to restart the VS Code.

# Set-up additional handy features.

There are a few handy fetures to set-up manyaaly in VS Code. They will make using Phenoscript extension easier.

## Disable word-based suggestions in VScode

By default, the snippets in VS Code will alsodisplay any text that you have ever typed in your files. It is much better to disable this in Phenoscript `.phs` files. To disable word-based suggestions for the Phenoscript language do the following: 

1. Open VS Code and press the Ctrl+Shift+P shortcut (or “Cmd+Shift+P on macOS) to access the Command Palette. 
2. In the Command Palette's search bar type “settings.json” and from the drop-down menu select "Open User Settings JSON". It will open settings.json file that looks something like this:

```json
{
// something is here ...

 "security.workspace.trust.untrustedFiles": "open",
// something is here ...

"settingsSync.ignoredSettings": []
}
```

3. Add '"[phs]": {"editor.wordBasedSuggestions": false },' to the file, so it looks like:

```json
{
// something is here ...

 "security.workspace.trust.untrustedFiles": "open",
// something is here ...

"[phs]": {"editor.wordBasedSuggestions": false },
"settingsSync.ignoredSettings": []
}

```

4. Save settings.json file and restart VS Code. Done!


## Highlight all selected occurrences of words

This handy feautre allows to quickly find the words and subwords in the text.

1. Go to VS Code Extensions, type [highlight-icemode extension](https://marketplace.visualstudio.com/items?itemName=iceliu.highlight-icemode) in the search bar and install it.
2. Open VS Code and press the Ctrl+Shift+P shortcut (or “Cmd+Shift+P on macOS) to access the Command Palette. 
3. In the Command Palette's search bar type “settings.json” and from the drop-down menu select "Open User Settings JSON". It will open settings.json file.
4. Add the text embedded under this scope '"workbench.colorCustomizations": {...}' to the settings.json. So, the final final looks similar to this:

```json
{
// something is here ...

 "security.workspace.trust.untrustedFiles": "open",
// something is here ...

"[phs]": {"editor.wordBasedSuggestions": false },

"workbench.colorCustomizations": {
    "editor.selectionBackground":
    "#FFFF96", 
    // 'you can set other color'
    "editor.findMatchBackground":
    "#FFFF96", 
    // 'you can set other color'
    "editor.selectionHighlightBackground":
    "#8f0541d4", 
    // 'required important'
    "editor.findMatchHighlightBackground":
    "#00000000", 
    // 'required important'
    "editor.wordHighlightBackground":
    "#00000000", 
    //'required important'
    "editorBracketMatch.border":
    "#FF0000", 
    //'you can set other color'
    "editorBracketMatch.background":
    "#0052cc" 
    // 'you can set other color'
},

"settingsSync.ignoredSettings": []
}

```

5. Save settings.json file. Done! You may need to restart VS Code.
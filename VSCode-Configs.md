## Configurar shortcuts para crear archivo y carpeta.

Para MacOs
1. Presionar cmd+shift+p (preferencias)
2. Escribir "Open Keyboard Shortcuts (JSON)" seleccionar y dar enter
3. Se abrirá un archivo llamado _keybindings.json_
4. Si el archivo está vacío, añadir lo siguiente:
`[`
  `{ `
    `"key": "ctrl+n",`
    `"command": "explorer.newFile",`
    `"when": "!editorFocus" `
  `},`
  `{ `
    `"key": "ctrl+shift+n",`
    `"command": "explorer.newFolder",`
    `"when": "!editorFocus" `
  `}`
`]`
5. Si el archivo NO está vacío, añadir lo siguiente:
 ` { `
    `"key": "ctrl+n",`
    `"command": "explorer.newFile"`
  `},`
  `{ `
    `"key": "ctrl+shift+n",`
    `"command": "explorer.newFolder"```
  `}`
# Installation and setup

JS-File-Uploader can be installed using npm:

```
npm i @massimo-cassandro/js-file-uploader
```

You can add JS-File-Uploader importing the bundled ES module version contained in the `dist` folder, or the original source from `src`:

```js
// bundled ESM version
import FileUploader from `@massimo-cassandro/js-fileuploader/dist/FileUploader.esm`;
```

```js
// source version
import FileUploader from `@massimo-cassandro/js-fileuploader/src/file_uploader`;
```

All the demo pages load JS-File-Uploader from `src`.


You can also use the UMD version directly in your browser:

```html
<script src="path/to/FileUploader.umd.min.js"></script>

// optional language
<script src="path/to/en.umd.min.js"></script>
```

`FileUploader.umd.min.js` exposes the `FileUploader` global variable, and `en.umd.min.js` exposes `fupl_strings_en`. Take a look to the [UMD demo](https://massimo-cassandro.github.io/js-file-uploader/demo/umd-version-demo.html) for a detailed example.

## CSS

You also need to add some css to make JS-File-Uploader work.

The best and easiest way is to use the SCSS files contained in the `scss` directory. However there is a compiled ` .css` file into `dist`.

You just need to import the `fileUploader.scss` file into your project. To customize the colors and other properties, change the values of the variables listed in `_fupl-default-variables.scss` before importing:

```scss
$fupl-outline-color: #ddd;
$fupl-outline-color-dragover: #e4d70d;
$fupl-background-color: #fbfbfb;
// ...

import 'scss/fileUploader.scss';
```

## Languages

JS-File-Uploader main language is Italian. An english translation is provided (but you may need to make some adjustments...).

To add other languages, you need to translate ʻen.js` or ʻit.js` (in the `src/i18n` directory) and use the new file when starting JS-File-Uploader:

```js
import FileUploader from `@massimo-cassandro/js-fileuploader/src/file_uploader`;

// exposes the var `my_lang`
import fupl_strings_en from 'path/to/new_language.js';

FileUploader({
  options: {
    // ... options ...
  },
  local_strs: my_lang
});
```

You can also send a pull request for you translation file, to have it included in future JS-File-Uploader distributions.


## Starting JS-File-Uploader

*todo*

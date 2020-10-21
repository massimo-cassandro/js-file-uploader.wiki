# About the demo

The examples in the demo folder use FileUploader directly from the ES6 modules in the  <code>src</code> folder, but you can easily use one of the other versions present in the “dist” folder.

They also do not use a server-side engine and therefore the server response is simulated thru a static json file (<code>demo/demo-assets/code server-side-demo-response.json</code>). However, there is a simple php example of server-side application (in <code>demo/xxxx</code>) that you can look at.

The demo uses some extra tools that are not needed in your projects: [Prism](https://prismjs.com/) and [js-beautify)](https://beautifier.io/).
For better clarity, they area managed with dedicated files, all contained in <code>demo/demo-assets</code> folder.

For the same reason, both [Bootstrap](https://getbootstrap.com) and [JQuery](https://jquery.com/) are loaded from CDNs when needed.

All the css and the js files really related to FileUploader are located in <code>demo/css</code> and <code>demo/js</code> folders. 

When needed, scss and js files are compiled or merged using [Codekit](https://codekitapp.com/).

## Demo pages structure

Each demo page consists of 5 boxes:

* The first is the real demo, which is an example of a FileUploader implementation
* The **Original Markup** box contains the html code used to activate FileUploader
* The **Javascript** box contains the code that calls the ES6 FileUploader library and instantiates the demo. The code is located in the JS file shown in parentheses  
* The **Generated markup** box contains the html code after Fileuploader parsing
* The last box, **Parsed FileUploader options**, contains the object generated merging (in this order):
    * the default options object (in `src/_default_options.js`)
    * the options set when FileUploader was instantiated (you can see them in the *Javascript* box)
    * the configuration retrieved from data attributes of `data-file-uploader` element. This object is the same you can see in the browser console, and both them are visible only when `debug` option is set to `true`.

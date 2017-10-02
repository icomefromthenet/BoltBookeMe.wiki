I am using a gulp build script to combine this applications font end assets and selected third party libraries. 

Third party libs are stored under the ``web/vendor/{library}`` directory for build script to find its expected that each library will have their java-script under 'js' folder, their CSS assets under 'css' folder and their Images under 'images' folder.

The build script will combine them all, if images have conflicting file names , this must be handled while building. 

Application assets are stored under the ``web`` directory with ``web/less``, hsving CSS assets using the LESS language and complied into CSS by the build script and stored under ``dist/css``, the directory ``web/js`` stores the javascript with each files being minified and stored under ``dist/js``.

Application styles are found in CSS file 'css\bookme.css' or 'bookme.less' before complied, vendor CSS is found in  'vendor/css/vendor.css', 

The applications scripts are structured as follows.
1. All script will extends the namespace ``bookme``.
2. The app.js will init each component,and each is placed in its own file and must have a public method called 'init'.


Assets are loaded using the BoltExtension::registerAssets() function.

The Assets are copied from the 'web/dist' dir into the bolt extension directory under ``bolt/extensions/local/icomefromthenet/bookme/web/dist``.   





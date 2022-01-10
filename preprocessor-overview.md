### Description.

Preprocessor is based on [[preprocess|https://github.com/jsoverson/preprocess ]] and is supported both on lua and widget workflows.

Syntax is comment based so you need to add directives inside comments in your .ts and .html files.

### Settings.
The contex where you can define vars and functions for preprocessor to use needs to be set in yourproject/gulpfile.ts/settings.ts.
If you start your project from a template like [Crayta-Typescript/Templates/BasicTemplate](../tree/main/Templates/BasicTemplate) you get a basic [settings.ts](../tree/main/Templates/BasicTemplate/gulpfile.ts/settings.ts)

### All directives

 - `@if VAR='value'` / `@endif`
   This will include the enclosed block if your test passes
 - `@ifdef VAR` / `@endif`
   This will include the enclosed block if VAR is defined (typeof !== 'undefined')
 - `@ifndef VAR` / `@endif`
   This will include the enclosed block if VAR is not defined (typeof === 'undefined')
 - `@include`
   This will include the source from an external file. If the included source ends with a newline then the
   following line will be space indented to the level the @include was found.
 - `@include-static`
   Works the same way as `@include` but doesn't process the included file recursively. Is useful if a large
   file has to be included and the recursive processing is not necessary or would otherwise take too long.
 - `@extend file.html` / `@endextend`
   This will use the source from the external file indicated with the `@extend` tag to wrap the enclosed block.
 - `@extendable`
   This tag is used to indicate the location in a file referenced using `@extend` where the block enclosed by `@extend` will be populated.
 - `@exclude` / `@endexclude`
   This will remove the enclosed block upon processing
 - `@echo VAR`
   This will include the environment variable VAR into your source
 - `@foreach $VAR in ARR` / `@endfor`
   This will repeat the enclosed block for each value in the Array or Object in ARR. Each value in ARR can be interpolated into the resulting content with $VAR.
 - `@exec FUNCTION([param1, param2...])`
   This will execute the environment FUNCTION with its parameters and echo the result into your source. The parameter
   could be a string or a reference to another environment variable.


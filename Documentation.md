# C-Interface

Data is stored internally in structs:

```
struct sass_options;
struct sass_context;
struct sass_file_context;
struct sass_data_context;
```

This mirrors very well how `libsass` uses these structures.

- `sass_options` holds everything you feed in before/for the compilation. There also exists `input_file` and `output_file`, because they are used to generate/calculate links in source-maps.
- `sass_context` holds all the data returned by the compilation step. 
- `sass_file_context` is a specific implementation that adds the `input_path` field
- `sass_data_context` is a specific implementation that adds the `input_source` field

## Common Pitfalls

### input_path

The `input_path` can be defined on `sass_options` and on `sass_file_context`. You only need to set it on `sass_options` if you want to oversteer how relative links for source-maps are generated. It is pretty usefull if you have a `sass_data_context` and know the original path. You normally don't set it on `sass_options` when using `sass_file_context`. Actually if you do not set it on `sass_options`, `sass_file_context` will do it itself.

### output_path

Be aware that `libsass` does not write the output file itself. This option merely exists to give `libsass` the proper information to generate links in the source-maps. The actual file has to be written by the actual binding/implementation. If the `output_path` is omitted, `libsass` tries to extrapolate one from the `input_path` by adding to or replacing the file ending with `.css`.

## 

## Internal structs

### sass_options

```
// Precision for fractional numbers
int precision;
```
```
// Output style for the generated css code
// A value from above SASS_STYLE_* constants
int output_style;
```
```
// Emit comments in the generated CSS indicating
// the corresponding source line.
bool source_comments;
```
```
// embed sourceMappingUrl as data uri
bool source_map_embed;
```
```
// embed include contents in maps
bool source_map_contents;
```
```
// Disable sourceMappingUrl in css output
bool omit_source_map_url;
```
```
// Treat source_string as sass (as opposed to scss)
bool is_indented_syntax_src;
```
```
// The input path is used for source map
// generating. It can be used to define
// something with string compilation or to
// overload the input file path. It is
// set to "stdin" for data contexts and
// to the input file on file contexts.
const char* input_path;
```
```
// The output path is used for source map
// generating. Libsass will not write to
// this file, it is just used to create
// information in source-maps etc.
const char* output_path;
```
```
// For the image-url Sass function
const char* image_path;
```
```
// Colon-separated list of paths
// Semicolon-separated on Windows
const char* include_paths;
```
```
// Path to source map file
// Enables the source map generating
// Used to create sourceMappingUrl
const char* source_map_file;
```
```
// Custom functions that can be called from sccs code
struct Sass_C_Function_Descriptor* c_functions;
```

### sass_context

```
// the config options
struct sass_options options;
```
```
// generated output data
char* output_string;
```
```
// generated source map json
char* source_map_string;
```
```
// error status
int error_status;
char* error_message;
```
```
// report imported files
char** included_files;
int num_included_files;
```

### sass_file_context

```
// base sass context
struct sass_context context;
```
```
// input file to read
const char* input_path;
```

### sass_data_context

```
// base sass context
struct sass_context context;
```
```
// provided source string
const char* source_string;
```

## SYNOPSIS

```
// create and initialize some specific context
struct sass_file_context* new_sass_file_context   (void);
struct sass_data_context* new_sass_data_context   (void);

// release all memory allocated and also ourself
void free_sass_file_context (struct sass_file_context* ctx);
void free_sass_data_context (struct sass_data_context* ctx);

// call the compilation step for the specific context
void compile_sass_file_context (struct sass_file_context* c_ctx);
void compile_sass_data_context (struct sass_data_context* c_ctx);
```

## Functional API

```
// getters for context from specific implementation
struct sass_context* sass_file_context_get_context(struct sass_file_context* ctx);
struct sass_context* sass_data_context_get_context(struct sass_data_context* ctx);

// getters for context options from sass_context
struct sass_options* sass_context_get_options(struct sass_context* ctx);
struct sass_options* sass_file_context_get_options(struct sass_file_context* ctx);
struct sass_options* sass_data_context_get_options(struct sass_data_context* ctx);

// create getter and setters for options
//  -> sass_option_set_source_map_file("file");
DECLARE_SASS_OPTION_ACCESSOR(const int, precision);
DECLARE_SASS_OPTION_ACCESSOR(const int, output_style);
DECLARE_SASS_OPTION_ACCESSOR(const bool, source_comments);
DECLARE_SASS_OPTION_ACCESSOR(const bool, source_map_embed);
DECLARE_SASS_OPTION_ACCESSOR(const bool, source_map_contents);
DECLARE_SASS_OPTION_ACCESSOR(const bool, omit_source_map_url);
DECLARE_SASS_OPTION_ACCESSOR(const bool, is_indented_syntax_src);
DECLARE_SASS_OPTION_ACCESSOR(const char*, input_path);
DECLARE_SASS_OPTION_ACCESSOR(const char*, output_path);
DECLARE_SASS_OPTION_ACCESSOR(const char*, image_path);
DECLARE_SASS_OPTION_ACCESSOR(const char*, include_paths);
DECLARE_SASS_OPTION_ACCESSOR(const char*, source_map_file);
DECLARE_SASS_OPTION_ACCESSOR(struct Sass_C_Function_Descriptor*, c_functions);

#define DECLARE_SASS_CONTEXT_GETTER(type, option) \
  type sass_context_get_##option (struct sass_context* ctx);

#define IMPLEMENT_SASS_CONTEXT_GETTER(type, option) \
  type sass_context_get_##option (struct sass_context* ctx) { return ctx->option; }

// create getter functions for context
//  -> sass_context_get_source_map_string();
DECLARE_SASS_CONTEXT_GETTER(const char*, output_string);
DECLARE_SASS_CONTEXT_GETTER(const int, error_status);
DECLARE_SASS_CONTEXT_GETTER(const char*, error_message);
DECLARE_SASS_CONTEXT_GETTER(const char*, source_map_string);
DECLARE_SASS_CONTEXT_GETTER(char**, included_files);
DECLARE_SASS_CONTEXT_GETTER(const int, num_included_files);

#define DECLARE_SASS_FILE_CONTEXT_SETTER(type, option) \
  void sass_file_context_set_##option (struct sass_file_context* ctx, type option);
#define IMPLEMENT_SASS_FILE_CONTEXT_SETTER(type, option) \
  void sass_file_context_set_##option (struct sass_file_context* ctx, type option) { ctx->option = option; }

// create setters for specific file context option
//  -> sass_file_context_set_input_path("input.scss");
DECLARE_SASS_FILE_CONTEXT_SETTER(const char*, input_path);

#define DECLARE_SASS_DATA_CONTEXT_SETTER(type, option) \
  void sass_data_context_set_##option (struct sass_data_context* ctx, type option);
#define IMPLEMENT_SASS_DATA_CONTEXT_SETTER(type, option) \
  void sass_data_context_set_##option (struct sass_data_context* ctx, type option) { ctx->option = option; }

// create setters for specific data context option
//  -> sass_data_context_set_source_string("A { color: red; }");
DECLARE_SASS_DATA_CONTEXT_SETTER(const char*, source_string);
```

## Example from `perl-libsass`

### init_sass_options
```
SV **input_path_sv          = hv_fetchs(perl_options, "input_path",           false);
SV **output_path_sv         = hv_fetchs(perl_options, "output_path",          false);
SV **output_style_sv        = hv_fetchs(perl_options, "output_style",         false);
SV **source_comments_sv     = hv_fetchs(perl_options, "source_comments",      false);
SV **omit_source_map_sv     = hv_fetchs(perl_options, "omit_source_map",      false);
SV **omit_source_map_url_sv = hv_fetchs(perl_options, "omit_source_map_url",  false);
SV **source_map_contents_sv = hv_fetchs(perl_options, "source_map_contents",  false);
SV **source_map_embed_sv    = hv_fetchs(perl_options, "source_map_embed",     false);
SV **include_paths_sv       = hv_fetchs(perl_options, "include_paths",        false);
SV **precision_sv           = hv_fetchs(perl_options, "precision",            false);
SV **image_path_sv          = hv_fetchs(perl_options, "image_path",           false);
SV **source_map_file_sv     = hv_fetchs(perl_options, "source_map_file",      false);
SV **sass_functions_sv      = hv_fetchs(perl_options, "sass_functions",       false);

if (input_path_sv)          sass_option_set_input_path          (sass_options, safe_svpv(*input_path_sv, ""));
if (output_path_sv)         sass_option_set_output_path         (sass_options, safe_svpv(*output_path_sv, ""));
if (output_style_sv)        sass_option_set_output_style        (sass_options, SvUV(*output_style_sv));
if (source_comments_sv)     sass_option_set_source_comments     (sass_options, SvTRUE(*source_comments_sv));
if (omit_source_map_sv)     sass_option_set_omit_source_map_url (sass_options, SvTRUE(*omit_source_map_sv));
if (omit_source_map_url_sv) sass_option_set_omit_source_map_url (sass_options, SvTRUE(*omit_source_map_url_sv));
if (source_map_contents_sv) sass_option_set_source_map_contents (sass_options, SvTRUE(*source_map_contents_sv));
if (source_map_embed_sv)    sass_option_set_source_map_embed    (sass_options, SvTRUE(*source_map_embed_sv));
if (include_paths_sv)       sass_option_set_include_paths       (sass_options, safe_svpv(*include_paths_sv, ""));
if (precision_sv)           sass_option_set_precision           (sass_options, SvUV(*precision_sv));
if (image_path_sv)          sass_option_set_image_path          (sass_options, safe_svpv(*image_path_sv, ""));
if (source_map_file_sv)     sass_option_set_source_map_file     (sass_options, safe_svpv(*source_map_file_sv, ""));
```

### compile_sass_file
```
struct sass_file_context* file_ctx = new_sass_file_context();
struct sass_context* ctx = sass_file_context_get_context(file_ctx);
struct sass_options* ctx_opt = sass_context_get_options(ctx);
sass_file_context_set_input_path(file_ctx, input_path);
SV* err = init_sass_options(ctx_opt, options);
if (!SvTRUE(err)) compile_sass_file_context(file_ctx);
finalize_sass_context(ctx, RETVAL, err);
free (sass_option_get_c_functions(ctx_opt));
free_sass_file_context(file_ctx);
```

It is recommended to only use the functional API and not access the structs directly!
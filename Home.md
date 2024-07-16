
Welcome to the Gollum wiki! See the documentation below, or view [screenshots](Screenshots) of some of Gollum's features.

**NB: Gollum and GitHub wikis have diverged. If you are reading this on GitHub, there are thus some very significant differences between the platform you're currently using and Gollum. If you want to test Gollum, give it a quick try by [installing](https://github.com/gollum/gollum#installation) it, or view some of the [screenshots](Screenshots). Plans to create a live demo are being tracked [here](https://github.com/gollum/gollum/issues/1599) -- all help is much appreciated!**

### Table of Contents:
1. [Configuration](#configuration)
1. [Hotkeys](#hotkeys)
1. [Setting page titles](#page-titles)
1. [Using subpages](#subpages)
1. [Template Filter](#template-filter)
1. [Page sanitization (security note)](#page-sanitization)
1. [Gollum tags](#tags)
1. [Gollum code blocks](#code-blocks)
1. [Gollum macros](#macros)
1. [YAML Metadata for Pages](#metadata)
1. [Diagrams](#diagrams)
1. [Mathematics](#mathematics)
1. [Bibliographies, citations, and footnotes](#bibliographies-citations-and-footnotes)
1. [CriticMarkup](#CriticMarkup-Annotations)
1. [Redirects](#redirects)
1. [Automation via hooks](#automation-via-hooks)
1. [HTML Elements](#HTML-Elements)
1. [Users and Authentication](#users-and-authentication)
1. [RSS Feed](#rss-feed)
1. [Miscellaneous Features](#miscellaneous-features)
1. [Migrating From Other Wikis](#migrating-from-other-wikis)

# CONFIGURATION

See [here](https://github.com/gollum/gollum#configuration) for a list of Gollum's command line options, and [[here|Sample-config.rb]] for an example of how to set those options programmatically using a `config.rb` or `config.ru` file.

Using a config file, you can also [[customize|Sample-config.rb#Customization]] a lot of Gollum's behavior.

# HOTKEYS

### On a Page

* `e`: Edit the Page

### In the Editor:
* `Ctrl/Cmd-S`: Save
* `Ctrl-Shift-P`: Toggle Preview

# PAGE TITLES

By default, a page's title will be its file path, relative to repository root (or page file dir), without extension (e.g. `/mordor/Sauron`).

### Custom titles via CLI1

If you start Gollum with the `--h1-title` option, then the first `<h1>` header on the page will be used. So, for example, this markdown page:

```markdown
# This is my title
# This is the first h1 that will be displayed
```

will be rendered with the `This is my title` page title. The first header rendered in the page's text will be `This is the first h1 that will be displayed`.

This option overrides the metadata syntax.

### Metadata titles

The syntax:

```yaml
---
title: My Overriden Title
---
```

Note that the YAML metadata must be the first piece of text on the page. See [Metadata](#metadata) for more info.

# SUBPAGES

Gollum allows you to add a header, sidebar and footer to pages. They will most probably be shared among several pages. Subpages affect all pages in their directory and any subdirectories that do not have a subpage of their own.

1. Header files are named `_Header.ext`, where `ext` is one of the supported formats' extensions.
2. Sidebar files are named `_Sidebar.ext`, where `ext` is one of the supported formats' extensions.
3. Footer files are named `_Footer.ext`, where `ext` is one of the supported formats' extensions.

Using the `--template-page` option, you can also use `_Template` file that will be used as the template for creating new pages. You can have different `_Template` files in different directories.

## Template Filter

A template filter is a function used to replace placeholders in templates with the content it returns.

### Example

#### Simple template filter

A template filter named `current_date` that returns the current date in the format `%Y-%m-%d`:
```ruby
# in config.rb

Gollum::TemplateFilter.add_filter('{{current_date}}', & -> () { Time.now.strftime("%Y-%m-%d") })
```

Example use in a template (`_Template.md`):
```markdown
# Daily Log, {{current_date}}
```

On the day of `2022-04-25`, it will be rendered into:

```markdown
# Daily Log, 2022-04-25
```

#### Context-aware template filter

**added in vTBD**

A template filter named `page_name` that returns the name of the page being created:

```ruby
# in config.rb

Gollum::TemplateFilter.add_filter("{{page_name}}", & -> (page) { page.name })
```

Example use in your template (`_Template.md`):
```markdown
# Daily Log, {{page_name}}
```

If you are creating a page named `2022-04-25.md`, the content of the page will be filled with:
```
# Daily Log, 2022-04-25
```


# PAGE SANITIZATION

For security and compatibility reasons, Gollum pages may not contain custom CSS, JavaScript, and potentially dangerous or unknown HTML markup. They will be stripped from the generated HTML. See the [Security](https://github.com/gollum/gollum/wiki/Security) page for more information.

# TAGS

**Note: Gollum's tag syntax `[[tag]]` conflicts with asciidoc's bookmark syntax. On Asciidoc pages, gollum's support for tags is thus turned off by default. See [[here|Customizing-rendering-settings]] for more info on how to turn it on.**

## Link tag

The link tag creates a clickable link to a resource. It has two forms:
* `[[linked-resource]]` - the created link's text will be equal to the resource's text
* `[[link-text|linked-resource]]` - the created link's text will be `link-text`

### Linking internal pages

The following tag will create a link to another Gollum page:

```
[[Bilbo Baggins]]
```

Or to disambiguate:

```
[[Bilbo Baggins.md]]
[[Bilbo Baggins.rst]]
```

Gollum's links resolve in the following way:
* a link `[[Foo]]` will try to find a matching page `Foo` **in the same directory as the linking page**.
* If you have a file `Foo` in your repository root, and want to link to it from a page inside a subdirectory (e.g. `Subir/Bar`), use an absolute path: `[[/Foo]]`.
  * When using Gollum's `--lenient-tag-lookup` option, a link `[[Foo]]` will resolve the first page with filename `Foo` *anywhere* in the wiki (still looking in the same directory, first). This mimics the behavior of older Gollum versions.

In previous versions of gollum, there were various limitations regarding filenames and internal linking that have been removed in version 5.0. See [here](https://github.com/gollum/gollum/wiki/5.0-release-notes#filename-handling) for an overview of the changes.

Note that you can also use whatever link syntax is used by a page's markup language. For example, on a Markdown page, you can use `[link text](href)` style pages. But these will be handled **by the markup rendering gem, and not by gollum**.

### Anchors

To link to a specific section in a file, use `[[Page.md#gollum]]`. Previously, the anchors would get very large because, in order to guarantee that every anchor was unique, they would include the headers above it, e.g. `#main-header_sub-header_sub-sub-header`. Instead, gollum now generates anchors according to the same scheme as GitHub:

```markdown
# Ecthelion

## Boromir

## Faramir

# Boromir

## Ecthelion
```
...generates these anchors:
```
#ecthelion
#boromir
#faramir
#boromir-1
#ecthelion-1 
```

### Linking external resources

Examples:
* `[[http://example.com]]`
* `[[link-text|http://example.com/pdfs/gollum.pdf]]`

### Linking internal files (not images or pages)

Identical to linking external resources, but the URLs must be paths:
* Either a relative path, e.g. `docs/diagram.png`. Relative paths point to a file relative to the page, where the link is defined. They must **not** be prefixed with a slash.
* Or an absolute path, e.g. `/docs/diagram.png`. Absolute paths point to a file relative to Gollum repository's root. They must be prefixed with a slash.

### Linking internal images

Identical to linking internal files, but also supports several special attributes:

1. `[[image-url|alt=text]]`
    * Text to display when the image is not found.
2. `[[image-url|frame]]`
    * Tells Gollum to place the image in a `<span class="frame">`, which will display a border around the image.
3. `[[image-url|align=position]]`
    * Tells Gollum to align the image in the given way. Position can be `left`, `center`, and `right`. Default: `left`.
4. `[[image-url|float]]`
    * Tells Gollum to float the image so that the text flows around it. This option can not be used with the `align=center` option. When floating is enabled and alignment is not specified, `align=left` is applied.
5. `[[image-url|height=value]]`
    * Set maximum height for the image. Values must be specified either with `px` or `em` unit.
6. `[[image-url|width=value]]`
    * Set maximum width for the image. Values must be specified either with `px` or `em` unit.

All of these attributes can be combined together simply by separating them with commas. (**Note**: [in older versions of gollum](https://github.com/gollum/gollum/wiki/5.0-release-notes#image-options), < 5.0, the separator used to be a pipe symbol). For example:

1. `[[image-url|frame, alt=text]]`
    * Tells Gollum to place the image in a `<span class="frame"> **and** uses the `alt`'s text as its caption.

## Include tag

Include the contents of a page into another (aka transclusion), rather than linking it:
```
[[include:path-to-page]]
```

## Table-of-contents (TOC) tag

Gollum provides a special tag for embedding a table of contents into a page:
```
[[_TOC_]]
```

Or with a max depth
```
[[_TOC_|levels = 3]]
```

**Notes:**
* It is case sensitive, so always use uppercase.
* It can also be inserted into subpages.

There is also a global TOC setting (disabled by default) that forces TOC into every page. Simply add the following line to your [configuration file](https://github.com/gollum/gollum#config-file):  
```ruby
Precious::App.set(:wiki_options, { :universal_toc => true })
```

## Escaping tags

In case a tag needs to be displayed on a page literally, preface the tag with a single quote:
```
''[[tag]]
```

# CODE BLOCKS

## Fenced code blocks (GitHub style)

Naturally, all pages can benefit from this syntax. Example:
    
    ```
    def foo
        puts 'bar'
    end
    ```

The block must be enclosed with three backticks.

**Indentation:**
* The opening backticks can be indented arbitrarily.
* The block's content should be indented at the same level as the opening backticks. If it is indented with an additional two spaces or one tab, they will be ignored (this makes the blocks easier to read in plaintext).
* The ending backticks must be indented at the same level as the opening backticks.

## Fenced code blocks (Kramdown style)

This syntax is available on Markdown pages when using the default kramdown renderer.

    ~~~~~~~~
    Here comes some code.
    ~~~~~~~~

The block must be enclosed with three or more tildes (~).

## Syntax highlighted code blocks

This is an extension to GitHub-style code blocks. Naturally, all pages can benefit from this syntax. Example:

    ```ruby
    def foo
        puts 'bar'
    end
    ```

**TODO:** verify and update this + maybe it's time to recap (https://rubygems.org/search?utf8=%E2%9C%93&query=pygments)

As you can see, the code's language/markup is defined next to the opening backticks. There are a variety of languages/markups to use and they depend on which syntax highlighter is currently used in Gollum:
* [Rouge](https://github.com/jayferd/rouge)
    * This is the default, unless Python and [Pygments](https://rubygems.org/gems/pygments.rb) is installed in your system. Then, Pygments have more priority.
    * [Language list for Rouge](https://github.com/jneen/rouge/wiki/List-of-supported-languages-and-lexers).
* [Pygments](https://rubygems.org/gems/pygments.rb)
    * Requires Python 2.5+ (2.7.x is recommended).
    * [Language list for Pygments](http://pygments.org/docs/lexers/).

Additionally, you can syntax highlight a file from your repository. Naturally, when the file is updated and the page refreshed in browser, the code snippet is updated as well:
    
    ```ruby:/lib/gollum/app.rb```

In this case, the `/lib/gollum/app.rb` file will be included in the page (transclusion), and syntax highlighted.

# MACROS

Besides tags, Gollum provides another layer of its own markup - macros. The main differences are:

* Tags are all predefined and can not be customized. Macros can be customized and you can even create your own.
* Different syntax.

## Default Macros

See [here](https://github.com/gollum/gollum/wiki/Standard-Macros) for a list of macros that gollum supports out of the box!

## Custom Macros

You can create your own custom macros for gollum-lib. Each Macro must:

1. Subclass the [Macro class](https://github.com/gollum/gollum-lib/blob/master/lib/gollum-lib/macro.rb).
2. Override the `render` method.
3. Be registered in Gollum. Therefore:
    * either start Gollum with the `--config` option and put your custom Macro class in the `config.rb` file,
    * or start Gollum via Rack and put your custom Macro class in the `config.ru` file.

For example, look at the implementation of the [AllPages Macro](https://github.com/gollum/gollum-lib/blob/master/lib/gollum-lib/macro/all_pages.rb).

**Notes:**
* If you have created a useful Macro, please consider making a pull request to [gollum-lib](https://github.com/gollum/gollum-lib). 
* If you have an idea for a useful Macro, please consider creating an issue for [gollum](https://github.com/gollum/gollum).

# METADATA

Gollum supports the use of YAML front matter, just as in e.g. [jekyll](https://jekyllrb.com/docs/frontmatter/). (In versions < 5.0, Gollum supported its own metadata syntax, which has been discontinued.)

Use the following syntax at the start of your document:

```
---
key: value
---
# Rest of the document here
```

Or you can close the YAML block with `...` instead of `---`.

### Gollum-predefined keys

Gollum looks for certain predefined keys in your YAML front matter to customize certain settings:
* `title`: see [above](#metadata-titles)
* `display_metadata`: set to `false` in order to stop the front matter from being rendered when viewing your page (see [Rendering front matter](#rendering-front-matter).
* `header_enum`: see [Header counting](#enabling-header-counting)
* ...more may be added in the future!

### Global metadata

You can also set global metadata for the wiki, which will be merged into each page's specific metadata. This way you can easily enable some settings for each page on the wiki. If a metada key is defined on the page it will override the same key in the global metadata. To use this, just define the `:metadata` key for your options hash when using a `config.rb`:

```ruby
Precious::App.set(:wiki_options, { :metadata => {'foo' => 'This will show up as metadata on each page!'} })
```

### Rendering front matter

By default, gollum renders YAML front matter at the start of the page in a table, [similar to github](https://github.com/blog/1647-viewing-yaml-metadata-in-your-documents). This will look as follows:

![YAML Frontmatter Preview](https://cloud.githubusercontent.com/assets/147111/24830034/04200f4e-1c7e-11e7-80f6-eea8b8a91a05.png)

However, gollum will **not** render the table when the only keywords used in the front matter are `title` and `header_enum`, i.e. when the front matter is used **only** [to override the page's title](#custom-titles) or to [enable header counting](#enabling-header-counting).

If you do not wish front matter to be displayed in this matter, there are two options:
* disable globally by running gollum with the `--no-display-metadata` command line option
  * or equivalently, by setting the wiki option `:display_metadata` in your `config.rb` to `false`
* disable on a per-page basis:
  * simply set `display_metadata: false` in your front matter!

### Enabling header counting

Using YAML frontmatter, you can enable header counting on a page. For instance:

```
---
header_enum: true
---
```
See the result [here](Screenshots#roman).

But it is also possible to specify another counter style, e.g. lower-roman, upper-alpha, etc. See [here](https://www.w3.org/TR/css-counter-styles-3/#predefined-counters) for a list of valid values. Example:

```
---
header_enum: 'tibetan'
---
```
See the result [here](Screenshots#tibetan).

# DIAGRAMS

## Mermaid diagrams

You can use [Mermaid](https://mermaid-js.github.io/) to render diagrams by running Gollum with the `--mermaid` option, and defining a diagram e.g as follows:

<pre>
```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    Alice-)John: See you later!
```
</pre>

## PlantUML diagrams

If you install and configure your own [PlantUML server](https://github.com/gollum/gollum/wiki/Custom-PlantUML-Server), Gollum can render PlantUML diagrams from source on a page. Courtesy of [PlantUML](http://plantuml.sourceforge.net/). For example:
```
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```

You can embed any of the diagram types supported by PlantUML: sequence diagrams, case diagrams, class diagrams, activity diagrams, component diagrams, object diagrams and even wireframe diagrams.

**Notes:**
* For wireframe diagrams, you must use the `*@startuml*` tag followed by the `*salt*` keyword syntax. The new `*@salt*` syntax is not supported. See [link](http://plantuml.sourceforge.net/salt.html).
* There cannot be empty lines inside the @startuml/@enduml block. PlantUML expects a single paragraph and adding empty lines in between will be read as multiple paragraphs.
* If you do not want to use your own PlantUML server, you can configure `https://www.plantuml.com/plantuml/png` as the server to use. See [here](https://github.com/gollum/gollum/wiki/Custom-PlantUML-Server#gollum-configuration) on how to configure which server to use.

# MATHEMATICS

To enable mathematical expressions in Gollum, start it with the `--mathjax` option. We recommend [this page](http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference) to learn about the syntax.

**Examples:**
* Inline math:  
    ```
    $a+b$ # Recommended syntax!
    \\(a*b\\)
    ```
* Display math:  
    ```text
    $$2^2$$ # Recommended syntax!
    \\[a/b\\] 
    ```
**NB: It is recommended to use the `$` and `$$` syntax, as Markdown and other page formats may interpret backslashes as escape characters.** It can thus be [unclear how many backslashes to use](https://github.com/gollum/gollum/issues/1765#issuecomment-1312812021).

By default, Gollum uses the `TeX-AMS-MML_HTMLorMML` config with the `autoload-all` extension. You can also set your own mathjax configuration by comitting a file named `mathjax.config.js` to the root of the repository and it will automagically be used.  

Here is the default configuration used by Gollum, which you can adapt for your own `mathjax.config.js`:

```javascript
    window.MathJax = {
      tex2jax: {
        inlineMath:  [ ['$','$'], ['\\(','\\)'] ], # Double backslashes because backslash is an escape character in JavaScript strings
        displayMath: [ ['$$','$$'], ['\\[','\\]'] ],
        processEscapes: true
      },
      TeX: { extensions: ["autoload-all.js"] }
    };
```


**Notes:**
* When using the `Org-mode` markup, you will have to wrap display math blocks in `#+BEGIN_HTML ... #+END_HTML` blocks.

# Bibliographies, citations, and footnotes.

Gollum comes with support for BibTeX bibliographies, as well as citations and footnotes in Markdown documents. Read more [here](https://github.com/gollum/gollum/wiki/BibTeX-and-Citations).

# CriticMarkup Annotations

Gollum now supports [CriticMarkup](http://criticmarkup.com/) annotations to suggest deletions or additions and add comments. Start gollum with the option `--critic-markup` to enable it. The editor features new minibuttons for CriticMarkup-related actions.

![Screen Shot 2020-03-23 at 17 53 01](https://user-images.githubusercontent.com/571173/77343164-8f1ba480-6d31-11ea-891f-b548345f387d.png)

# Redirects

Gollum supports redirects: after a page is renamed, visiting the old page will automatically send you to the new location. This works via a YAML file called `.redirects.gollum` which should be located in and committed to the root of the gollum repository. Redirects are automatically added after page renames. They may also be added manually by adding entries to the YAML file directly. The format is a straightforward hash with format `old_path: new_path`:
```yaml
---
Home.old.md: Home.md
subdir/Home.md: Home.md
tobemoved.md: wastobemoved.md
```

This feature is enabled by default. Setting `:redirects_enabled` to false in `config.rb` will disable this feature.

# Automation via hooks

See [[Hooks]].

# HTML Elements

The ```commonmarker``` processor has HTML elements (e.g. the ```<detail>``` tag) turned off by default for safety reasons. You can change this by overriding the settings for ```commonmarker``` in Gollum's ```config.rb``` by adding:

```
GitHub::Markup::Markdown::MARKDOWN_GEMS['commonmarker'] = proc { |content, options: {}|
  CommonMarker.render_html(content, [:UNSAFE, :GITHUB_PRE_LANG], [:tagfilter, :autolink, :table, :strikethrough])
}
```

This should be OK from a safety perspective as Gollum implements its own sanitization. See this [issue](https://github.com/gollum/gollum/issues/1825) for the associated discussion.

# Users and Authentication

## Users

You can customize Gollum to dynamically or statically set the values for the author info (name and email) of a commit using a [middleware](Gollum-via-Rack#Setting-author-info-and-commit-notes-using-middleware). Authentication solutions like OmniGollum and gollum-auth (see [below](#authentication)) offer this feature out of the box.

## Authentication

Out of the box, Gollum doesn't support user authentication. Separate projects exists that add various kinds of authentication to Gollum:

* [OmniGollum](https://github.com/arr2036/omnigollum) adds OmniAuth for Gollum.  With OmniGollum one can add numerous OAuth providers (Github, Google, etc) to perform authentication.
* [gollum-auth](https://github.com/bjoernalbers/gollum-auth) provides HTTP basic auth for Gollum.

There are some third party guides to add secure authentication to Gollum via OmniGollum:

- [Installing Gollum with SSL authentication and Disqus comments on Ubuntu](https://projects.davidplanella.org/open-source/gollum-wiki-installation#adding-secure-authentication) by David Planella
- [Gollum authentication guide](http://ronnieroller.com/Gollum) by Ronnie Roller

# RSS Feed

Under `/gollum/feed/`, you can find an RSS (v2.0) feed of the latest changes to the wiki. It shows the most recent X changes, where X is determined by the `:pagination_count` option (10 by default). You can change this option in a `config.rb`:

```ruby
Precious::App.wiki_options[:pagination_count] = 15
```

# Miscellaneous Features

* [[Right To Left Language Support|5.0 Release Notes#support-for-right-to-left-direction-text]] (RTL)
* [[Edit Sections|5.0-release-notes#editable-sections]] | [[Screenshot|Screenshots#viewing-and-editing-pages-globaltoc-macro]]
* Download raw page contents by appending `?raw` to a URL, e.g.: `http://localhost:4567/Bilbo.md?raw`

# Migrating From Other Wikis

The [caramelize](https://github.com/Dahie/caramelize) project provides functionality allowing you to migrate from other wiki systems to Gollum. It has out of the box support for WikkaWiki and Redmine Wiki, but also offers an API for defining other input wiki systems.

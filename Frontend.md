
## HTML & CSS

**HTML**: Hypertext Markup Language. `Content-Type: text/html`
**XML**: Extensible Markup Language - markup language and file format for storing, transmitting, and reconstructing arbitrary data.
**XHTML**: Extensible HyperText Markup Language. `Content-Type: application/xhtml+xml`. XHTML is XML conforming HTML4.
**HTML5** - currently the latest version of HTML.
**CSS**: Cascading Style Sheets - style sheet language used for describing the presentation of a document written in a markup language such as HTML or XML (including XML dialects such as SVG, MathML or XHTML).
**CSS3** is a latest standard of CSS.

#### Responsive design tips
 - `<meta>` `viewport` attribute
 - `<img>` `srcset` attribute
 - use relative units
 - media queries

#### Graphics
 - Raster images - WebP, JPEG, PNG, GIF, ICO, BMP
 - `<svg>` - Scalable Vector Graphics.
 - `<canvas>` element is used to draw graphics, on the fly, via JavaScript.
 - WebGL - JavaScript API for rendering high-performance interactive 3D and 2D graphics.
 - Video - MP4, WebM, OGG

#### Fonts
The fonts applied to your HTML can be controlled using the `font-family` property. This takes one or more font family names. When displaying a webpage, a browser will travel down a list of font-family values until it finds a font available on the system it is running on.

##### Web safe fonts
Generally available across all systems:
 - Arial, sans-serif
 - Verdana, sans-serif
 - Tahoma, sans-serif
 - Trebuchet MS, sans-serif
 - Courier New, monospace
 - Georgia, serif
 - Times New Roman, serif

##### Custom fonts
The `@font-face` CSS at-rule specifies a custom font with which to display text; the font can be loaded from either a remote server or a locally-installed font on the user's own computer.
The `font-display` descriptor determines how a font face is displayed based on whether and when it is downloaded and ready to use.
All major browsers support WOFF/WOFF2.

##### Font Formats
 - The Web Open Font Format (WOFF)
 - The Web Open Font Format (WOFF 2.0)
 - TrueType (TTF)
 - OpenType Fonts (OTF)
 - SVG Fonts/Shapes
 - Embedded OpenType Fonts (EOT)

#### Web Accessibility (A11y) tips
 - All semantic features of HTML are used for the correct purpose at all times.
 - WAI-ARIA - provides useful additional semantics to enhance accessibility.
 - Mobile accessibility - TalkBack on Android and VoiceOver on iOS.
 - Custom accessibility implementations.

#### Screen resolution

##### Pixel density
 - Pixel density of screen - the number of physical pixels per size unit.
 - Pixel density in a media format - the information to determine real-world dimension or real-world quality.

**Pixel density** is generally measured in **PPI (Pixels Per Inch)** and sometimes in Pixels Per Centimetre (ppcm or pixels/cm). 
**DPI: Dots per inch** has the same unit and a similar meaning with PPI. Originally, PPI is used for digital files and digital displays, and DPI is used for printers. Sometimes, PPI and DPI are used interchangeably.

##### Pixels can be:
 - **Physical pixel** - a physical object, the screen's physical pixel.
 - **Logical pixel** (in web context - **CSS Pixel**) - logically defined by the OS. Used for CSS calculations.

##### Pixel Ratio
**DPR: Device Pixel Ratio** - the number of physical pixels per logical pixel. Typical logical DPR are @1x, @1.5x, @2x, @3x.

**CSS Pixel** * **Device Pixel Ratio** = **Device Pixels**

##### Units

**CSS units:**
 - Absolute: px, pt, pc, in, cm, mm
 - Relative: %, em, rem, vw, vh, vmin, vmax, ex, ch

**CSS resolution units:**
 - `dpi` - (usually 72 or 96) dots per inch.
 - `dpcm` - dots per centimeter
 - `dppx` or `x` - number of dots per `px` unit. Due to the 1:96 fixed ratio of CSS `in` to CSS `px`, `1dppx` is equivalent to `96dpi`.

**Dimension unit in Android:s**
 - `dp` (or `dip`): logical DPR-independent pixel.
 - `sp`: scale-independent pixel - scaled by font size.
 - `pt`: point.
 - `px` (not recommended): physical pixel (test required)
 - `mm`: can be inferred from in.
 - `in`: physical size in inch.

**Dimension unit in iOS**: `pt` - logical pixel.

## Frontend bundling

#### Bundling tools
- Package managers: npm, yarn
- Module bundler: webpack
- Tasks runners: gulp, grunt
- ESLint
- Babel
- Autoprefixer
- Browserslist

#### Programming languages compiled to JavaScript
 - TypeScript
 - CoffeeScript

#### JavaScript modules types
 - ES6 native modules (`export`/`import`)
 - AMD: Asynchronous Module Definition (`define()`/`require()`)
 - CommonJS: `require()` / `exports` object.
 - UMD: Universal Module Definition (Global Variable module + CommonJS + AMD)

#### Frameworks and libraries
 - Vue.js
   - Vue Router
   - VueX - state management pattern + library
   - Nuxt.js - framework for creating Vue.js applications

 - React (or React.js, or ReactJS)
   - React Native - cross-platform UI framework, brings React's declarative UI framework to iOS and Android, using native controls.
   - Next.js - framework for creating React applications

 - Redux - State Container Framework (usually using with React or Angular)
 - Angular
 - Ember.js
 - Meteor.js
 - Backbone.js
 - Knockout.js
 - Underscore
 - Lodash
 - jQuery

#### CSS preprocessors
- **Sass** — (.sass) Syntactically Awesome Style Sheets.
- **SCSS** — (.scss) Sassy CSS. SCSS is a nested metalanguage, as valid CSS is valid SCSS with the same semantics.
- **LESS** — (.less) Leaner Style Sheets.
- **Stylus** — (.styl)


## Web Browser

### Browser engines
 - Blink - Chrome (ver.>=28), Microsoft Edge (ver.>=79), Opera (ver.>=15), Vivaldi, Brave and other Chromium-based browsers and frameworks.
 - WebKit - Safari, Chrome (ver.<28)
 - Gecko - Firefox, Thunderbird
 - EdgeHTML - Microsoft Edge (ver.<=44)
 - Trident (MSHTML) - Internet Explorer
 - Presto - Opera (ver.<15)

### JavaScript engines
 - **V8** from Google is the most used JavaScript engine. Google Chrome and the many other Chromium-based browsers use it, as do applications built with CEF, Electron, or any other framework that embeds Chromium. Other uses include the Node.js and Deno runtime systems.
 - **SpiderMonkey** is developed by Mozilla for use in Firefox and its forks.
 - **JavaScriptCore** is Apple's engine for its Safari browser.
 - **Chakra** is the engine of the Internet Explorer browser.

### Web APIs
 - DOM
 - CSSOM
 - Fetch API, XMLHttpRequest (XHR)
 - Web Storage API (`sessionStorage` and `localStorage`)
 - Web Workers API
 - Canvas API
 - Console API
 - Beacon
 - etc.

### AJAX
**Asynchronous JavaScript And XML** is an approach to make updates in UI, without page reloading.
AJAX is a combination of:
 - Fetch API (`XMLHttpRequest` or `XHR`) - to request data from a web server.
 - JavaScript and HTML DOM - to display or use the data.

### Browser request sequence
1. URI parsing.
2. DNS Lookup: get IP of domain name.
3. TCP/IP handshake with server. (for secure connection also TLS Negotiation is required).
4. HTTP request to the webserver.
5. Receiving HTTP response.
6. Handling HTTP response according to its contents (Status, Content-type, etc).

### Handling HTML response
1. Parse HTML
  - Tokenization
  - Building the Document Object Model (DOM) tree (with nodes)
  - Building the CSS Object Model (CSSOM)
  - Building the Accessibility Tree (AOM)
  - Loading external resources (js, css, fonts, images, iframes, etc)
  - JavaScript compilation and execution
2. Render
 - Building the Render tree (combining the DOM and CSSOM)
 - Layout (nodes positioning)
 - Paint
 - Compositing (z-index)

**Render-blocking resources in HTML**
- `<script>` without both `defer` and `async` attributes.
- `<link rel="import">` without `async` attribute.
- `<link rel="stylesheet">` tag that:
  - without `disabled` attribute
  - without `media` attribute that matches the user's device specifically. `media="all"` is considered render-blocking.

**Reflow and Repaint**
 - **Reflow** (Layout + Repaint + Compositing)
 - **Repaint** and/or **Re-Compositing** - if layout not affected

Document manipulations, that may cause Reflow or Repaint:
 - DOM modifications (using DOM API)
 - CSS modifications
 - User's events (scroll, click, etc)

#### Fundamental document events
`DOMContentLoaded` event triggers on `window` object after HTML document has been completely parsed, without waiting for external resources.

`load` event triggers on `window` object after whole page has loaded, including all dependent resources such as stylesheets and images. `load` event can also trigger on sme other elements (`img`, etc.).

// TODO: unload, send stats

### Web page metrics
**TTFB**: Time to First Byte - seen as the time between clicking a link and the first bit of content coming in.
**FP**: First Paint - the first time any pixel becomes visible to the user.
**FCP**: First Contentful Paint - time stamp is when the browser first rendered any text, image (including background images), non-white canvas or SVG. This excludes any content of iframes, but includes text with pending webfonts. This is the first time users could start consuming page content.
**TTI**: Time To Interactive - the time from the first request which led to the DNS lookup and SSL connection to the page becomes interactive.


### Event Loop and Concurrency model
The following section explains an abstraction model of concurrency. The real implementation depends on environment (browser engine (V8), node.js, etc).

JavaScript is **synchronous**, and **single-threaded** because it has only one **call stack**.

**Call stack** is a data structure that contains current execution context stack (LIFO principle, Last-in First-out). A function invocation (call) pushes the call stack, and pops it out after execution.

#### Web browser Event Loop

**Event Loop** keeps running continuously and executes:
1. **Tasks** aka **Macrotasks** - single item from the top of **Task Queue** aka **Callback Queue** aka **Macrotask Queue** (v8 term) (FIFO principle, First-in First-out).
2. **Jobs** aka **Microtasks** - all items (until the queue is empty) from **Jobs Queue** aka **PromiseJobs** aka **Microtask Queue** (v8 term) (FIFO principle, First-in First-out).
3. **Render**: `requestAnimationFrame()`, CSS calculation, layout, painting, etc.

Event loop goes to the next step only after previous step completion (**call stack** is empty). So, each step execution locks event loop cycle. One circle is one frame, ideal frame rate per second is around 60.

##### Tasks aka Macrotasks

Sources, that queue **Tasks**:
- Code itself, `<script src="...">` loads
- Web APIs:
  - Timers: `setTimeout()`, `setInterval()`
  - `requestAnimationFrame()`
  - `requestIdleCallback()`
  - Fetch API
  - DOM Event
  - Websockets API
  - Worker
  - etc.

**Web APIs** are not part of JavaScript interpreter, so they run asynchronously and does not block **call stack**. On **Web APIs** code completion, it pushes callback to the **Task Queue**.

##### Jobs aka Microtasks

Sources, that queue **Jobs**:
- `Promise`, `async`, `await`
- Mutation observer

#### Node.js Event Loop
1. timers;
2. pending callback;
3. idle, prepare;
4. poll;
5. check;
6. close callbacks.

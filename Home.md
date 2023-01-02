# Fullstack web developer mindmap

## Web software stacks

Stack usually includes such platform components as: operating system, web server, database management system, programming language.

Common stacks:
- **LAMP**: Linux, Apache, MySQL/MariaDB, PHP/Perl/Python
- **LAPP**: Linux, Apache, PostgreSQL, PHP/Perl/Python
- **LEMP/LNMP**: Linux, Nginx, MySQL/MariaDB, PHP/Perl/Python
- **MEAN**: MongoDB, Express.js, AngularJS/Angular, Node.js
- **MERN**: MongoDB, Express.js, React.js, Node.js
- **MEVN**: MongoDB, Express.js, Vue.js, Node.js
- **MAMP**: macOS, Apache, MySQL/MariaDB, PHP/Perl/Python
- **WAMP**: Windows, Apache, MySQL/MariaDB, PHP/Perl/Python
- **WIMP**: Windows, IIS, MySQL/MS SQL Server/MS Access, PHP/Perl/Python/PowerShell
- **WINS**: Windows, IIS, .NET, SQL Server

## Backend languages and frameworks
- Scripting languages:
  - **PHP**: Laravel, Symfony, Yii2, CodeIgniter, CakePHP, Zend/Laminas Project, Phalcon
  - **Python**: Django, Flask, Pyramid
  - **Ruby**: Ruby on Rails, Sinatra, Grape
  - **Perl**: Catalyst, Mojolicious, Dancer
  - **JavaScript** (in **Node.js** runtime): Express.js, Koa.js, Meteor.js
- Compiled languages:
  - **Go** aka **Golang**: beego, echo, revel
  - **Java**: Spring, Struts, Grails
  - **C#**: .NET
  - **Kotlin**: Ktor, Kweb, Spark
  - **Scala**: Chaos, PlayFramework

## Web apps

**Multi-page application (MPA)** - navigation causes page reload.

**Single-page application (SPA)** - client-server interaction with AJAX, without page reloading.

**Graceful degradation** is the practice of building your web functionality so that it provides a certain level of user experience in more modern browsers, but it will also degrade gracefully to a lower level of user in experience in older browsers. This lower level is not as nice to use for your site visitors, but it does still provide them with the basic functionality that they came to your site to use; things do not break for them.

**Progressive enhancement** is similar, but it does things the other way round. You start by establishing a basic level of user experience that all browsers will be able to provide when rendering your web site, but you also build in more advanced functionality that will automatically be available to browsers that can use it.

**Progressive web app (PWA)** - are web apps that use service workers, manifests, and other web-platform features in combination with progressive enhancement to give users an experience on par with native apps. PWAs provide a number of advantages to users — including being installable, progressively enhanced, responsively designed, re-engageable, linkable, discoverable, network independent, and secure.

**Service Worker**
Service Worker is a script that works on browser background without user interaction independently. It essentially act as proxy servers that sit between web applications, the browser, and the network (when available). With this script, you can track network traffic of the page, manage push notifications and develop “offline first” web applications with Cache API.

**Server-side Rendering (SSR)** - rendering a client-side or universal app to HTML on the server.
**Client-Side Rendering (CSR)** - Client-side rendering (CSR) means rendering pages directly in the browser using JavaScript. All logic, data fetching, templating and routing are handled on the client rather than the server. Usually using JS-framework.
**Prerendering**: running a client-side application at build time to capture its initial state as static HTML.
**Rehydration**: “booting up” JavaScript views on the client such that they reuse the server-rendered HTML’s DOM tree and data.

**Mobile first**, as the name suggests, means that we start the product design from the mobile end which has more restrictions, then expand its features to create a tablet or desktop version.

**Responsive design** respond to changes in browser width by adjusting the placement of design elements to fit in the available space.

**Adaptive design** has multiple fixed layout sizes. When the site detects the available space, it selects the layout most appropriate for the screen. Resizing the browser has no impact on the design.

## Development tools
- **Version Control System (VCS)**: Git, Subversion (SVN), Mercurial
- **Code hostings**: GitHub, GitLab, BitBucket, SourceForge
- **IDE**: PhpStorm, Visual Studio Code, PyCharm, Sublime Text, Brackets, Atom

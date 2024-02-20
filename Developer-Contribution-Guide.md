## Concepts & Conventions

The Elements project was started in 2019, has gone through various iterations and we have learned a lot along the way. We are very open to discussing changes to our ways of working over at the discussions section in this repo. Agreed chances to patterns of development, workflow and so on will make their way into this guide and will become the de-facto standard going forward.

In the interim, we ask that contributors stick to the basic conventions below.

### (Almost) Zero dependency

Early versions of Elements leveraged a lot of third-party components to get to market quickly. This proved to be a mistake for a few reasons:

* Lack of granular control over design, required by our design teams. Theming third party components was more time consuming than writing the CSS ourselves and meant a mountain of override files.
* Dependency management was really hard. Upgrading and maintaining Elements around other developer's release cycles and updates was time consuming and painful.
* Lack of control over markup and compatibility with other apps. See below for specific sections on the library aims - third party dependency prevented us from being able to offer a decent DX for non-react users and made compatibility with other libraries hard.

As such, we settled on an almost zero dependency approach. There are some edge exceptions;

* React Components still assume you are working in a React App - React is a peer-dependency.
* The [Linaria](https://github.com/callstack/linaria) CSS-in-JS library is used to generate CSS classes. While the source code depends on it, Linaria is zero-runtime and so is really a compile time step, where the CSS is extracted into a style sheet and classes are inlined in the React Components. As such Linaria is not strictly a dependency and does not need to be installed by a project using elements.

### Presentational, Native First & Generic

We recognise that there are many use-cases for Elements. Many teams will have their own behaviours they will wish to implement, will have their own preferred libraries for tasks like building forms and will want to extend functionality to suit their application.

| The core goal of Elements is to implement the Reapit Design System



### Component Syntax

### Accessibility

### Non-React Devs

### Code Style & Tests

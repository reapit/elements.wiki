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

We recognise that there are many use-cases for Elements. Many teams will have their own behaviours they will wish to implement, will have their own preferred libraries for tasks like building forms and will want to extend functionality to suit their application. A core principle of the library is therefore to focus on the presentational over the functional.

> The core goal of Elements is to implement the Reapit Design System

With this in mind, please keep the following guidelines in mind when contributing:

* Try to avoid using JS where there are native HTML and CSS options - users can decide if they want a "fancy" date-picker or select box and implement themselves - our aim is to offer a styled native input.
* Keep in mind compatibility with other common libraries. React Hook Form for example is used extensively internally and leverages passing refs to the underlying HTML element - we should ensure we don't break this compatibility by ensuring form inputs behave as if they were standard native react tags.
* Extend the HTML interface - similarly to the above, where a Component returns a native element eg an input, the interface of the component should extend the default props of the native tag eg `interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> { }`. This ensures you can pass any valid input prop to your Elements Input using the `{...rest}` operator. 
* Rely on callback props
* Many of our users do not work with React and as such, will use the classes like Bootstrap. Clearly, they will not get the full benefits however, always keep in mind offering an "MVP" experience for non-React devs, where they can add their own JS to toggle classes on and off in whatever framework to re-create the React experience.

### Component Syntax

### Code Style & Tests

* ESLint & Prettier
* Jest Tests
* Storybook docs

### Accessibility
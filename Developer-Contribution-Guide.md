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

With this in mind, please keep the guidelines below in mind when contributing. In all cases, the codebase should serve as a reference point since they are well established patterns.

* Try to avoid using JS where there are native HTML and CSS options - users can decide if they want a "fancy" date-picker or select box and implement themselves - our aim is to offer a styled native input.
* Keep in mind compatibility with other common libraries. React Hook Form for example is used extensively internally and leverages passing refs to the underlying HTML element - we should ensure we don't break this compatibility by ensuring form inputs behave as if they were standard native react tags.
* Extend the HTML interface - similarly to the above, where a Component returns a native element eg an input, the interface of the component should extend the default props of the native tag eg `interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> { }`. This ensures you can pass any valid input prop to your Elements Input using the `{...rest}` operator. 
* Rely on callback props. Beyond presentational JavaScript, we want to allow users to have the flexibility to implement their own business logic, and if necessary, maintain their own wrapper around Elements e.g. pagination controls or nav bars. As such, try to ensure you are passing appropriate callbacks to components as props that allow enough flexibility to customise the component behaviour.
* Many of our users do not work with React and as such, will use the classes like Bootstrap. Clearly, they will not get the full benefits however, always keep in mind offering an "MVP" experience for non-React devs, where they can add their own JS to toggle classes on and off in whatever framework to re-create the React experience.
* React Shorthands vs Component Trees. Following the above whist we want a good non-react experience, when using React, we want to reduce the amount of code teams write. A solid approach to this is to export both individual classes / linaria tags, and a React Short hand component that adds additional presentational functionality. This approach means we can offer an "MVP" for non-react users or, users that want more flexibility and a "batteries included" component for the typical React use case, with config options as props.
* Mobile first support - all components should be functional at all resolutions. Please try to follow a mobile-first approach to writing media queries, with the queries modifying the base mobile CSS at each larger resolution.
* Accessibility - this is an area the library requires remediation. There are tickets in the backlog to add Storybook accessibility testing to the stack. In the interim, please follow a "good citizen" principle when working on the project and if you can see an accessibility improvement you can make, please do so and include in your PR.

### Component Syntax

When using an Elements React Component, you are essentially importing a series of JSX elements with classes added to them - see above regarding Linaria.

Base styles are largely handled by `PascalCased` react components, whereas modifiers are handled by standalone `camelCased` classes that are applied using the `className` prop.

All of out component and class names are then `kebab-cased` by the compiler for use in your code.

By convention **all** classes are prefixed by the `el-` modifier, to avoid conflicting with any other similar CSS classes you may have on your page.

Take the contrived example below;

```tsx
import { FooBar, elFooMod } from '@reapit/elements'

const MyComponent = () => <FooBar className={elFooMod}>My cool content</FooBar>
```

This will render your cool content like this:

```html
<div class="el-foo-bar el-foo-mod">My cool content</div>
```

The styled component base has provided you the `.el-foo-bar` class and the modifier has applied `.el-foo-mod` as an additional style.

In all the stories we expose all classes as React components, bundled together for convenience, plus the raw css classes as JSX components, and the compiled css classes - this gives the developer maximum flexibility over how to implement Elements.

> Don't forget to export your component from the root manifest index.ts file or it won't be included in the NPM package!

We also ship a number of helper classes to handle things like `flexbox` sizing and `spacing` with margins and padding. 

Non-React users can then just add the classes to their markup seen in the rendered markup `canvases` on each page of the docs.

### Project Structure Conventions

With the v5 release refactor, we aim to achieve a consistent project structure for each component exported from the library, building developer familiarity and consistent separation of concerns. 

At the highest level, everything exported from the project lives in the `/src` directory, where there is an `index.ts` file that is the entry point when the library is compiled for NPM distribution. When adding a new component, it's own `index.ts` should be added to the main index or it will not be included in the distributed lib.

At the next level up, the main directories are as follows (reference the Accordion component as an example):

**Components:** Each component in Storybook has it's own subdirectory within, containing;
- `index.ts` - a barrel file exporting every component, type, function and style you wish to export from the main lib
- `styles.ts` - containing all the component specific linaria components / classes being exported
- `types.ts` - containing the component interfaces and defined types to be exported
- `<<component-name>>.tsx` - the main React component molcule, complete with any auxiliary functions that handle behaviour
- `<<component-name>>.atoms.tsx` - where the main component is made up of composed atoms that you wish to also export to allow maximum developer flexibility
- `<<component-name>>.story.tsx` - the rendered components to be included in the documentation `.mdx` file
- `<<component-name>>.mdx` - the docs for the component rendering the story variants
- `__tests__` - directory containing relevant jest unit tests, one file per file, following the same naming convention as the tested file, but with the `.test.ts` suffix
**Hooks:** 

### Documenting Components

### Code Style & Tests

* Code style can be divisive and is a largely unproductive debate. Aside from the functional guidelines above we don't enforce a style guide, beyond adhering to ESLint and Prettier standards included in PR checks. Beyond this, we just ask that contributors look at the library as is and try to stick to the conventions already implemented.
* The project is heavily unit tested using Jest. Whilst we do not enforce any code coverage levels, the expectation is that any code changes or additions have appropriate test coverage included for the change requested.
* Storybook docs - many developers internally and externally use these docs, please use the existing docs as a guide as to the level of detail expected for each story.

## v5 Component Refactoring

From July '24 until completion of a v5 release candidate, we are conducting a methodical refactor of each component to achieve:

* Design system parity: The aim is to be 100% compliant with the Reapit Design System where possible. There will likely be some edge cases, for example the Material UI datepicker used by the Design Team can be used internally but would not be part of Elements. 
* Code consistency: Whilst the codebase is relatively uniform, developer experience would be improved for both users and contributors if the codebase were harmonised.
* Introduce patterns: We have typically been good at documenting component atoms and molecules, however, we are far less good at documenting how users should implement pages and solve problems. For this version, we will bring a patterns section to the docs that will serve as a developer guide for common UI problems.

### Component Specification

Each component will have its own ticket for refactor. Any ticket in the "TODO" column on the Kanban board is considered ready for dev by the Product and Design team, and can be picked up by any developer in the team. Similarly, any ticket in "To Review" is still awaiting finalised specification and will be moved to "TODO" when ready.

Each ticket will have a specification and follow the same [basic template pattern](https://github.com/reapit/elements/issues/new?assignees=&labels=v5%2C+feature&projects=&template=v5-component.md&title=v5+component+refactor%3A+) - the spec will include, where relevant:

- **Is new component or existing?**

_The vast majority of components will be pre-existing in the library however, in some cases a new component may be required_

- Is the component being re-named?

_At this release, some components will be re-named to align with the Design System naming conventions, for example, `Nav` will become `AppBar` in the v5 release_

- Is the component design signed off by product and design?

_This is just to inform developers that a ticket is ready for dev. If a given component is required and this is not signed off, reach out to the Product & Design teams in the first instance to determine progress_

- Guide to component structure & documentation in storybook:

_A link to this guide, for ease of reference_

- Link to DS in Figma:

_A direct link to the relevant component design in the Figma Design System_

- Link to Elements Audit in Figma:

_If the component is pre-existing, the Design Team will have audited the component with detailed notes on any changes that need to be made to align with the Design System - this section will direct link to the audit notes in Figma_

- Additional behavioural specification:

_Any additional notes for the developer - perhaps there is an animation to implement, or there needs to be a breakdown of the component into atoms and a composed React version_

- Accessibility requirements:

_Whilst a lot of work has been done to improve accessibility in the library recently, v5 gives us an opportunity to implement best practice in this area. Relevant links to specifications for each component will be supplied_

### Developer Checklist

Developers picking up a ticket should follow the developer checklist to ensure all development tasks are completed prior to requesting a pull request.

- [ ] Styles alignment between Design System and Elements as per above.
- [ ] Check design tokens in Figma and implement CSS variable tokens if available for relevant component
- [ ] Align with accessibility standards / spec as per above.
- [ ] If relevant, break down component into `Styles Only` and `React` component structures
- [ ] Ensure all variants of components are documented as appropriate 
- [ ] Ensure unit test coverage is adequate for component
- [ ] Update documentation in MDX file as per guidelines
- [ ] Changelog updated to reflect a single beta version per component ideally.

### Breaking Changes



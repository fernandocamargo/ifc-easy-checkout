# IFC Easy Checkout

> [!IMPORTANT]
> **Archive Notice**: This repository exists purely for archival and portfolio purposes. It represents my first production React application, built circa 2015, and serves to demonstrate my long-standing involvement in the React ecosystem and modern web development.

> [!WARNING]
> This codebase uses legacy technologies and patterns from 2015 (React 0.13.1, Flux, RequireJS). It is **not maintained** and should not be used as a reference for modern React development practices.

> [!NOTE]
> **Authorization**: I was authorized by Infracommerce to make this code publicly available for portfolio and archival purposes.

## Overview

**IFC Easy Checkout** is a complete e-commerce checkout [single-page application (SPA)](https://developer.mozilla.org/en-US/docs/Glossary/SPA) built for [Infracommerce](https://www.infracommerce.com.br/), targeting the Brazilian market. This project represents a significant milestone as my **first attempt at using [React](https://react.dev/) in a production, professional environment**.

### What It Does

A full-featured checkout flow handling:
- Shopping cart management (add, remove, update quantities)
- Multi-step checkout process: Cart → Authentication → Payment → Confirmation
- Customer authentication (login, registration, guest checkout)
- Brazilian address management with [CEP (postal code)](https://en.wikipedia.org/wiki/C%C3%B3digo_de_Endere%C3%A7amento_Postal) integration
- Multiple payment methods (credit card, debit card, [boleto bancário](https://en.wikipedia.org/wiki/Boleto), [PayPal](https://www.paypal.com/))
- Discount coupon application
- Order creation and confirmation

---

## Historical Context

> [!NOTE]
> **Timeline**: Built circa **2015** using React 0.13.1
>
> This codebase captures a fascinating moment in web development history—the transitional period when teams were moving from jQuery-dominated applications to React-based SPAs, before the modern tooling ecosystem existed.

### What Makes This Historical

When this was built:
- ✓ React was still using [`React.createClass`](https://reactjs.org/docs/react-without-es6.html) (pre-[ES6 classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes))
- ✓ [**Mixins**](https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html) were the primary pattern for sharing composable behavior between components
- ✓ [**Flux**](https://github.com/facebook/flux) was the state management pattern ([Redux](https://redux.js.org/) didn't exist yet)
- ✓ [**RequireJS**](https://requirejs.org/)/[AMD modules](https://github.com/amdjs/amdjs-api/blob/master/AMD.md) were standard (before [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules))
- ✓ [JSX](https://legacy.reactjs.org/docs/introducing-jsx.html) required runtime transformation or manual build steps
- ✓ [**jQuery**](https://jquery.com/) and React coexisted in the same codebase
- ✓ [**Gulp**](https://gulpjs.com/) was the primary build tool (before [Webpack](https://webpack.js.org/) dominance)

---

## Technology Stack

### Frontend Technologies

**Core Framework:**
- **[React.js 0.13.1](https://legacy.reactjs.org/blog/2015/03/10/react-v0.13.html)** - Early React with [`createClass`](https://reactjs.org/docs/react-without-es6.html) syntax
- **[Flux](https://github.com/facebook/flux)** - Facebook's original unidirectional data flow architecture ([Flux documentation](https://facebookarchive.github.io/flux/))
- **[RequireJS](https://requirejs.org/)** - AMD module loader with JSX plugin for runtime compilation
- **[jQuery](https://jquery.com/) 2.1.3** - DOM manipulation and AJAX requests
- **[Director.js](https://github.com/flatiron/director)** - Client-side routing

**UI & Styling:**
- **[SASS/SCSS](https://sass-lang.com/)** - 47 stylesheet files with modular architecture
- **[Font Awesome](https://fontawesome.com/)** - Icon library
- **[qtip2](https://github.com/qTip2/qTip2)** - Tooltip system for validation feedback
- **[Classnames](https://github.com/JedWatson/classnames)** - Dynamic CSS class generation

**Utilities:**
- **[Lodash](https://lodash.com/) 3.3.1** - Functional utilities
- **[Mustache](https://github.com/janl/mustache.js)** - Templating engine
- **[jQuery InputMask](https://github.com/RobinHerbots/Inputmask)** - Form input masking

### Build Tools & Development

**Task Runner:**
- **[Gulp.js](https://gulpjs.com/)** - Complete build automation pipeline
- **[Browserify](http://browserify.org/)** - Module bundling
- **[React Tools](https://www.npmjs.com/package/react-tools) 0.12.2** - JSX transformation
- **[Browser-Sync](https://browsersync.io/)** - Development server with live reload

**Code Quality:**
- **[JSHint](https://jshint.com/)** - JavaScript linting
- **[EditorConfig](https://editorconfig.org/)** - Code style consistency

**Asset Optimization:**
- **[gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css)/[js](https://www.npmjs.com/package/gulp-minify)/[html](https://www.npmjs.com/package/gulp-minify-html)** - Asset minification
- **[gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin)** - Image optimization
- **[gulp-gzip](https://www.npmjs.com/package/gulp-gzip)** - GZIP compression
- **[gulp-sftp](https://www.npmjs.com/package/gulp-sftp)** - Production deployment

---

## Architecture

### Flux Implementation

Classic [**Flux architecture**](https://facebookarchive.github.io/flux/docs/in-depth-overview) with unidirectional data flow:

```
Actions → Dispatcher → Stores → Components → Actions
```

[Flux](https://github.com/facebook/flux) was Facebook's original application architecture for building client-side web applications. It complements React's composable view components by utilizing a unidirectional data flow, predating modern solutions like [Redux](https://redux.js.org/), [MobX](https://mobx.js.org/), or [Zustand](https://github.com/pmndrs/zustand).

**Key Components:**
- **[Actions](https://facebookarchive.github.io/flux/docs/actions-and-the-dispatcher)** (`/js/action/`) - Action creators for checkout operations
- **[Dispatcher](https://facebookarchive.github.io/flux/docs/dispatcher)** (`/js/dispatcher/`) - Central event bus using Facebook's Flux Dispatcher
- **[Stores](https://facebookarchive.github.io/flux/docs/overview#stores)** (`/js/store/`) - Application state containers (Cart, Customer, Order, Payment, Address) extending [EventEmitter](https://nodejs.org/api/events.html)
- **Components** (`/js/component/`) - React UI components that subscribe to store changes

### Project Structure

```
/src
  /js
    /action/          # Flux action creators
    /behavior/        # React mixins (Base, Validation, Modal, DOM)
    /component/
      /helper/        # Reusable UI components (forms, text, layout)
      /widget/        # Business logic components (cart, auth, payment)
    /constant/        # Action type constants
    /dispatcher/      # Flux dispatcher
    /store/           # Flux stores
    /util/            # API utilities
    /vendor/          # Third-party libraries
  /sass/              # SCSS stylesheets
  /html/              # Static HTML templates
  /images/            # Application images and icons
  /json/              # Mock data for development
```

### React Patterns (2015 Era)

**Component Architecture:**
- 65+ React components built with [`React.createClass`](https://reactjs.org/docs/react-without-es6.html)
- **[Mixin pattern](https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html)** for shared behavior (pre-hooks era)
- [PropTypes](https://legacy.reactjs.org/docs/typechecking-with-proptypes.html) for runtime type checking
- Manual [`shouldComponentUpdate`](https://legacy.reactjs.org/docs/react-component.html#shouldcomponentupdate) optimization
- [Refs](https://legacy.reactjs.org/docs/refs-and-the-dom.html) for direct DOM access

**Mixins: The Pre-Hooks Composition Pattern**

Before React Hooks (introduced in 2019), **[mixins](https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html)** were the primary method for sharing reusable, composable behavior between components. This codebase implements several custom mixins:

- **`BaseBehavior`** - Core component lifecycle and common utilities
- **`ValidationBehavior`** - Form validation logic with tooltip error display
- **`ModalBehavior`** - Modal dialog management and interactions
- **`DOMBehavior`** - DOM manipulation helpers (scrolling, focusing)
- **`StringBehavior`** - String formatting and manipulation utilities

Components would "mix in" these behaviors to gain their functionality:

```javascript
var MyComponent = React.createClass({
  mixins: [BaseBehavior, ValidationBehavior],
  // Component implementation...
});
```

This pattern predated:
- [React Hooks](https://react.dev/reference/react) (2019) - `useState`, `useEffect`, custom hooks
- [Higher-Order Components (HOCs)](https://legacy.reactjs.org/docs/higher-order-components.html) - Functional composition pattern
- [Render Props](https://legacy.reactjs.org/docs/render-props.html) - Component-based composition

**Mixin Use Cases in This Codebase:**

Each mixin solved specific cross-cutting concerns:

1. **`BaseBehavior`** - Foundation mixin providing:
   - Component initialization utilities
   - Common helper methods
   - Shared lifecycle hooks

2. **`ValidationBehavior`** - Form validation system:
   - Input validation rules (email, CPF, phone, credit card)
   - Error state management
   - Integration with [qtip2](https://github.com/qTip2/qTip2) for displaying validation errors as tooltips
   - Real-time validation feedback

3. **`ModalBehavior`** - Modal dialog management:
   - Open/close modal states
   - Backdrop click handling
   - ESC key to close
   - Body scroll locking when modal is open

4. **`DOMBehavior`** - DOM manipulation utilities:
   - Smooth scrolling to elements
   - Focus management
   - Element position calculations
   - DOM queries and traversal

5. **`StringBehavior`** - String formatting:
   - Brazilian currency formatting (R$)
   - CPF/CNPJ masking
   - Phone number formatting
   - Text truncation and sanitization

**Modern Equivalents:**

These mixins would today be implemented as:
- [Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks) (`useValidation`, `useModal`, `useScrollTo`)
- [Context API](https://react.dev/reference/react/createContext) for shared state
- Utility libraries like [React Hook Form](https://react-hook-form.com/) or [Formik](https://formik.org/) for validation
- UI libraries like [Radix UI](https://www.radix-ui.com/) or [Headless UI](https://headlessui.com/) for modals

**Notable Patterns:**
- **[Container/Presentational](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)** component separation
- **Behavior mixins** for cross-cutting concerns (validation, modals, DOM utilities)
- **Compound components** for complex widgets
- **Event delegation** for performance optimization
- **Serialization pattern** - Components expose `serialize()` methods for form data collection

---

## Features Deep Dive

### Multi-Step Checkout Flow

**Step 1: Cart Container**
- Display cart items with product details
- Quantity adjustment
- Item removal
- Discount coupon application
- Real-time total calculation

**Step 2: Authentication Container**
- Customer login
- New user registration
- Guest checkout option
- Password recovery
- Address management:
  - CEP (Brazilian postal code) lookup with auto-fill
  - Multiple address support
  - Add/remove addresses
- Shipping method selection

**Step 3: Payment Container**
- Tabbed interface for payment methods
- Credit card processing:
  - Real-time card type detection by BIN
  - Installment selection
  - CVV validation
- Debit card support
- Boleto (Brazilian bank slip) generation
- PayPal integration

**Step 4: Confirmation Container**
- Order summary
- Final confirmation
- Success messaging

### Brazilian Market Specific

- **Portuguese language** throughout the application
- **[CEP](https://en.wikipedia.org/wiki/C%C3%B3digo_de_Endere%C3%A7amento_Postal) integration** for address lookup (Brazilian postal code system)
- **[Boleto bancário](https://en.wikipedia.org/wiki/Boleto)** payment method (Brazilian bank slip payment system)
- **Brazilian credit card** processing with local payment processors
- **Local validation** patterns ([CPF](https://en.wikipedia.org/wiki/CPF_number)/[CNPJ](https://en.wikipedia.org/wiki/CNPJ), Brazilian phone formats)

---

## Development Workflow

### Setup

Requires [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/).

```bash
npm install          # Install dependencies
```

### Development

```bash
gulp                 # Start dev server with watch and live reload
                     # Server runs at http://localhost:3000
```

### Production Build

```bash
gulp --deploy        # Build and optimize for production
gulp --sftp          # Deploy to remote server via SFTP
```

### Build Pipeline

1. **Clear** - Remove previous build artifacts
2. **SASS Compilation** - SCSS → CSS with autoprefixer
3. **JavaScript** - JSHint → RequireJS optimization → Concatenation
4. **HTML** - Template injection and minification
5. **Images** - Optimization and sprite generation
6. **Assets** - Copy fonts and JSON files
7. **Source Maps** - Generate for debugging
8. **Watch** - Auto-rebuild on file changes

---

## Code Statistics

- **129 JavaScript/JSX files** (excluding node_modules)
- **65+ React components** (createClass instances)
- **47 SCSS files**
- **204 total source files**
- **Multiple JSON mock files** for development

---

## Key Learnings & Takeaways

> [!NOTE]
> **What This Project Represents**
>
> This codebase demonstrates:
> - Early adoption of React in production environments (2015)
> - Understanding of Flux architecture principles
> - Experience with complex e-commerce workflows
> - Professional build tooling and deployment practices
> - Brazilian market-specific requirements
> - Transitional development practices (jQuery → React migration)

### Technical Achievements

- ✓ Built a production-grade SPA with 65+ components
- ✓ Implemented complete Flux architecture from scratch
- ✓ Created reusable component library (helper components)
- ✓ Integrated complex payment processing workflows
- ✓ Developed sophisticated build and deployment pipeline
- ✓ Managed state across multi-step checkout flow
- ✓ Implemented real-time validation with user feedback

### Historical Significance

This project showcases my involvement in the React ecosystem since its **early days (2015)**, demonstrating:
- Nearly **10 years** of experience with [React](https://react.dev/) and modern frontend development
- Adaptability through major ecosystem shifts:
  - [Flux](https://github.com/facebook/flux) → [Redux](https://redux.js.org/) → [Context API](https://react.dev/reference/react/createContext) → Modern state management
  - [`React.createClass`](https://reactjs.org/docs/react-without-es6.html) → [ES6 Classes](https://react.dev/reference/react/Component) → [Hooks](https://react.dev/reference/react)
  - [Mixins](https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html) → [HOCs](https://legacy.reactjs.org/docs/higher-order-components.html) → [Render Props](https://legacy.reactjs.org/docs/render-props.html) → [Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
  - [RequireJS](https://requirejs.org/) → [Browserify](http://browserify.org/) → [Webpack](https://webpack.js.org/) → [Vite](https://vitejs.dev/)
  - [Gulp](https://gulpjs.com/) → [Webpack](https://webpack.js.org/) → Modern bundlers
- Foundation in core architectural patterns that informed modern practices
- Experience building production applications in transitional technology periods

---

## License

This code is archived for portfolio purposes. Original work done for Infracommerce.

I was authorized by Infracommerce to make this codebase publicly available for archival and portfolio purposes.

---

## About This Archive

This repository is maintained as a historical artifact and portfolio piece. It represents a snapshot of web development in 2015 and my early professional work with React. While the technologies are outdated, the architectural decisions, problem-solving approaches, and comprehensive implementation demonstrate skills that have evolved with the ecosystem over the past decade.

**Not recommended for:**
- Modern project reference
- Learning current React patterns
- Production use

**Useful for:**
- Understanding React's evolution
- Historical perspective on Flux architecture
- Portfolio demonstration of long-term ecosystem involvement
- Seeing pre-modern-tooling development workflows

---

## Further Reading

### Historical React Documentation & Articles

- [React 0.13.0 Release Notes](https://legacy.reactjs.org/blog/2015/03/10/react-v0.13.html) - The version used in this project
- [React Without ES6](https://reactjs.org/docs/react-without-es6.html) - `React.createClass` documentation
- [Mixins Considered Harmful](https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html) - Dan Abramov's article on why React moved away from mixins
- [Smart and Dumb Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) - Container/Presentational pattern

### Flux Architecture

- [Flux Official Documentation](https://facebookarchive.github.io/flux/) - Facebook's archived Flux docs
- [Flux GitHub Repository](https://github.com/facebook/flux) - Original Flux implementation
- [Flux In Depth Overview](https://facebookarchive.github.io/flux/docs/in-depth-overview) - Detailed architecture explanation
- [Getting to Know Flux](https://scotch.io/tutorials/getting-to-know-flux-the-react-js-architecture) - Tutorial on Flux patterns

### Build Tools & Module Systems

- [RequireJS Documentation](https://requirejs.org/docs/api.html) - AMD module loader
- [AMD API Specification](https://github.com/amdjs/amdjs-api/blob/master/AMD.md) - Asynchronous Module Definition
- [Gulp.js Documentation](https://gulpjs.com/docs/en/getting-started/quick-start) - Task automation
- [Browserify Handbook](https://github.com/browserify/browserify-handbook) - Module bundling guide

### React Evolution

- [Introducing Hooks](https://legacy.reactjs.org/docs/hooks-intro.html) - React 16.8 (2019) feature that replaced mixins
- [Higher-Order Components](https://legacy.reactjs.org/docs/higher-order-components.html) - Alternative to mixins
- [Render Props](https://legacy.reactjs.org/docs/render-props.html) - Another composition pattern
- [React History Timeline](https://react.dev/community/versioning-policy#all-release-channels) - React's version history

### Brazilian E-commerce Context

- [Boleto Bancário System](https://en.wikipedia.org/wiki/Boleto) - Brazilian payment method
- [CEP System](https://en.wikipedia.org/wiki/C%C3%B3digo_de_Endere%C3%A7amento_Postal) - Brazilian postal codes
- [CPF Number](https://en.wikipedia.org/wiki/CPF_number) - Brazilian tax ID system

---

*Built with ⚛️ React 0.13.1 in 2015*

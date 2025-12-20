# IFC Easy Checkout

> [!IMPORTANT]
> **Archive Notice**: This repository exists purely for archival and portfolio purposes. It represents my first production React application, built circa 2015, and serves to demonstrate my long-standing involvement in the React ecosystem and modern web development.

> [!WARNING]
> This codebase uses legacy technologies and patterns from 2015 (React 0.13.1, Flux, RequireJS). It is **not maintained** and should not be used as a reference for modern React development practices.

> [!NOTE]
> **Authorization**: I was authorized by Infracommerce to make this code publicly available for portfolio and archival purposes.

## Overview

**IFC Easy Checkout** is a complete e-commerce checkout single-page application (SPA) built for Infracommerce, targeting the Brazilian market. This project represents a significant milestone as my **first attempt at using React in a production, professional environment**.

### What It Does

A full-featured checkout flow handling:
- Shopping cart management (add, remove, update quantities)
- Multi-step checkout process: Cart → Authentication → Payment → Confirmation
- Customer authentication (login, registration, guest checkout)
- Brazilian address management with CEP (postal code) integration
- Multiple payment methods (credit card, debit card, boleto, PayPal)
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
- ✓ React was still using `React.createClass` (pre-ES6 classes)
- ✓ Flux was the state management pattern (Redux didn't exist yet)
- ✓ RequireJS/AMD modules were standard (before ES6 modules)
- ✓ JSX required runtime transformation or manual build steps
- ✓ jQuery and React coexisted in the same codebase
- ✓ Gulp was the primary build tool (before Webpack dominance)

---

## Technology Stack

### Frontend Technologies

**Core Framework:**
- **React.js 0.13.1** - Early React with `createClass` syntax
- **Flux** - Facebook's original unidirectional data flow architecture
- **RequireJS** - AMD module loader with JSX plugin for runtime compilation
- **jQuery 2.1.3** - DOM manipulation and AJAX requests
- **Director.js** - Client-side routing

**UI & Styling:**
- **SASS/SCSS** - 47 stylesheet files with modular architecture
- **Font Awesome** - Icon library
- **qtip2** - Tooltip system for validation feedback
- **Classnames** - Dynamic CSS class generation

**Utilities:**
- **Lodash 3.3.1** - Functional utilities
- **Mustache** - Templating engine
- **jQuery InputMask** - Form input masking

### Build Tools & Development

**Task Runner:**
- **Gulp.js** - Complete build automation pipeline
- **Browserify** - Module bundling
- **React Tools 0.12.2** - JSX transformation
- **Browser-Sync** - Development server with live reload

**Code Quality:**
- **JSHint** - JavaScript linting
- **EditorConfig** - Code style consistency

**Asset Optimization:**
- **gulp-minify-css/js/html** - Asset minification
- **gulp-imagemin** - Image optimization
- **gulp-gzip** - GZIP compression
- **gulp-sftp** - Production deployment

---

## Architecture

### Flux Implementation

Classic unidirectional data flow:

```
Actions → Dispatcher → Stores → Components → Actions
```

**Key Components:**
- **Actions** (`/js/action/`) - Action creators for checkout operations
- **Dispatcher** (`/js/dispatcher/`) - Central event bus
- **Stores** (`/js/store/`) - Application state (Cart, Customer, Order, Payment, Address)
- **Components** (`/js/component/`) - React UI components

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
- 65+ React components built with `React.createClass`
- Mixin pattern for shared behavior (pre-hooks)
- PropTypes for runtime type checking
- Manual `shouldComponentUpdate` optimization
- Refs for direct DOM access

**Notable Patterns:**
- **Container/Presentational** component separation
- **Behavior mixins** for cross-cutting concerns
- **Compound components** for complex widgets
- **Event delegation** for performance
- **Serialization pattern** - Components expose `serialize()` methods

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
- **CEP integration** for address lookup
- **Boleto payment** method (bank slip payment)
- **Brazilian credit card** processing
- **Local validation** patterns (CPF, phone formats)

---

## Development Workflow

### Setup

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
- Nearly **10 years** of experience with React and modern frontend development
- Adaptability through major ecosystem shifts (Flux → Redux, createClass → Hooks, etc.)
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

*Built with ⚛️ React 0.13.1 in 2015*

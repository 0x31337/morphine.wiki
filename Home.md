# 📘 Morphine Framework Documentation

Welcome to the official documentation of the **Morphine PHP Framework**.
This guide is intended for developers using Morphine to build web applications, and it provides in-depth technical guidance for getting started, understanding core components, and mastering the framework’s structure and flow.

---

## 📂 Documentation Structure (Table of Contents)

Each section below links to a separate page of the documentation wiki:

- [Getting Started](./01.-Getting-Started)
- [Project Structure](./02.-Project-Structure)
- [Routing and Events](./03.-Routing-and-Events)
- [Themes and Templates](./04.-Themes-and-Templates)
- [Views and Renders](./05.-Views-and-Renders)
- [Assets Management](./06.-Assets-Management)
- [Models](./07.-Models)
- [Operations](./08.-Operations)
- [Database Logic](./09.-Database-Logic)
- [AJAX Interface](./10.-Ajax-Interface)
- [Validation Rules](./11.-Validation-Rules)
- [Pagination](./12.-Pagination)
- [Security Practices](./13.-Security)
- [Global Helper Functions](./14.-Common-Global-Helper-Functions)
- [Misc Directory](./15.-Misc-Directory)
- [Command Line Tool](./16.-CLI)
- [FAQs](./17.-FAQs)

> 📚 **For architectural insights and validation details, see** [Applied Implementation of the MORE Architecture in the Morphine Framework](./Applied-Implementation-of-the-MORE-Architecture-in-the-Morphine-Framework).

---

## 🧑‍💻 Overview

**Morphine** is a security-first, structure-driven, and developer-friendly PHP framework.  
It follows the **MORE architecture**:

- **Models** – Responsible for read-only data access.
- **Operations** – Handle data mutations and file I/O.
- **Renders** – Control the rendering logic and template binding.
- **Events** – Serve as the routing layer.

Developers work exclusively inside the `/application` directory, while the core logic is encapsulated in `/base`.

---

## 🚀 PHP 8+ & Composer Autoloading

Morphine is fully compatible with **PHP 8+** and uses **Composer** for PSR-4 autoloading. All classes are namespaced according to PSR-4 standards. To regenerate the autoloader after making changes to class files or namespaces, run:

```bash
composer dump-autoload
```

### Namespace Conventions
- Core framework: `Morphine\Base\...`
- Application code: `Morphine\Application\...`

---

## ✅ Using This Documentation

- Each topic is broken down into small pages for clarity.
- Code snippets are included where appropriate.
- Examples are based on common usage patterns.
- Advanced sections follow the basic usage examples.

---

> 📌 **Note**  
> If you’re using Morphine and would like to contribute, please refer to the contribution guidelines once published.

---

➡️ **[Start with Getting Started](./01.-Getting-Started)** to set up your application.

## Overview

CourtListener is currently undergoing a comprehensive redesign of the entire front-end, with the main goal of improving user experience by enhancing both visual design and overall accessibility.

To do this, we're using an incremental approach by rolling out new pages one at a time behind a [waffle][w] flag (`use_new_design`). This means you can only see redesigned pages as they are created if we have opted you into this waffle. If you have the waffle enabled, using CourtListener becomes more difficult, since some pages will be upgraded and others will not.

This is also an opportunity to improve DX and modernize our frontend stack, which is why we're using entirely different tools from those in current templates. Instead of using Bootstrap, DTL includes, and a lot of custom CSS, we're now using [Tailwind CSS][tw] for styling, [Django Cotton][cotton] for components, and [AlpineJS][alpine] for interactivity. In this wiki you will find an explanation of how we're using each of these tools, and the reasoning behind it.

[w]: https://waffle.readthedocs.io/en/stable/
[tw]: https://v3.tailwindcss.com/docs/utility-first
[cotton]: https://django-cotton.com/
[alpine]: https://alpinejs.dev/start-here

---

### Incremental Approach

The incremental roll-out is managed transparently by the `IncrementalNewTemplateMiddleware`, which checks the waffle flag and if enabled, swaps the old template with the new one. To do this, we append `v2_` to the name of the template *exactly as it's referenced in the view*, which means if the template is referenced as `"help/index.html"`, then the new template should be in `"v2_help/index.html"`, **not** `"help/v2_index.html"`.

To help ensure the old and new templates remain in sync, we include a prominent notice at the very top of the legacy templates as we include their new version. This alerts devs that any new changes to templates must be completed in both versions. Use the following format, updating the path to match the new template:

<details>
<summary>Notice</summary>

```html
{% comment %}  
╔═════════════════════════════════════════════════════════════════════════╗
║                               ATTENTION!                                ║  
║ This template has a new version behind the use_new_design waffle flag.  ║  
║                                                                         ║  
║ When modifying this template, please also update the new version at:    ║  
║ cl/simple_pages/templates/v2_help/alert_help.html                       ║  
║                                                                         ║  
║ Once the new design is fully implemented, all legacy templates          ║  
║ (including this one) and the waffle flag will be removed.               ║  
╚═════════════════════════════════════════════════════════════════════════╝  
{% endcomment %}
```

</details>

---

### New Stack

#### TailwindCSS

To keep styles consistent across the entire site and make development easier, we now use [TailwindCSS][tw] instead of custom CSS in `override.css`. This means any new templates must NOT contain any custom CSS from `override.css`, as that file is not included in the new base template and will eventually be removed once the new design is launched.

All branding values like colors, spacing and fonts should be added to the `tailwind.config.js` file whenever possible, and any other custom styles in the `input.css` file (both files are under `cl/assets/tailwind`). However, it is highly discouraged to create new utility classes unless strictly necessary to prevent the CSS file from growing too much and therefore getting [harder to maintain][maintainability]. In this case, we don't mind some repetition within the same file: we can always use IDE tools like multi-cursor editing.

The way Tailwind generates the final CSS stylesheet is by scanning all the directories included in the `content` section in `tailwind.config.js`. Any classes added in files not tracked by Tailwind will be missed, so make sure the files where you're using Tailwind classes are listed!

This also means the classes **should never be dynamically added** to the HTML. If you do something like `text-greyscale-${this.isActive ? '800' : '400'}`, it will **NOT** be recognized by tailwind. Instead you should do `${this.isActive ? 'text-greyscale-800' : 'text-greyscale-400'}` or some other way in which the full class name is visible before any code execution.

##### TailwindCSS Summary

- Include branding values in `tailwind.config.js`.
- Include custom styles in `input.css`, but avoid doing so unless necessary.
- Include files with Tailwind classes in the `content` section of the `tailwind.config.js` file.
- Do not generate classes dynamically, or Tailwind will NOT include them in the final stylesheet.

[maintainability]: https://v3.tailwindcss.com/docs/utility-first#maintainability-concerns

---

#### Django Cotton

Why use another library for components when we can simply use DTL's `{% include %}` tags, along with the `{% extends %}` and `{% block %}` system? As it turns out, [for a lot of reasons][dtl-limitations]! Some of them are:
- HTML tag-like syntax allows IDE's to recognize components as HTML elements, unlike `{% include %}`.
- Multi-line definition support: this makes development much easier, and is not supported by Django native where you can't have line breaks within tags. Having all attributes visible at once makes it easier to know at a glance what's going on.
- Decouples child and parent templates, unlike the use of `{% block %}` and `{% extends %}` tags which are tightly coupled.
- Named slots.
- [etc][more-cotton]...

[dtl-limitations]: https://github.com/wrabit/django-cotton?tab=readme-ov-file#limitations-in-django-that-cotton-overcomes
[more-cotton]: https://medium.com/@willabbott/introducing-django-cotton-revolutionizing-ui-composition-in-django-ea7fe06156b0

##### Django Cotton Conventions

To create a component, save the HTML under `cl/APP_NAME/templates/cotton` using snake_case for the filename, for example `my_component.html`. Then, you can call the component using kebab-case prefixed by `c-` from any other template, for example `<c-my-component />`. No need to import it or register anywhere else: Django Cotton picks it up automatically if you follow those conventions.

In general, most reusable components should be included in `cl/assets/templates/cotton`, unless they are only relevant to a specific app in the project, in which case they should be in the appropriate app's templates dir.

##### Component Attributes

Components can declare a [set of attributes][cotton-vars] with or without default values as key-value pairs via the `<c-vars />` tag, that should be placed at the top of a component. Only a single `<c-vars />` tag is supported per component.

[cotton-vars]: https://django-cotton.com/docs/components#vars

```html
{# my_component.html #}

<c-vars title />

<div>
    <h2>{{ title }}</h2>
</div>
```

```html
{# view.html #}

<c-my-component title="What's up!" />
```

Passing an attribute to a component will, by default, treat it as a string. [To pass dynamic data][cotton-dynamic-data], like objects from the view context or other python types like integers or lists, prepend `:` to the attribute name. Note you should not call context variables using curly braces when using this notation: `:some-attr="{{ some_context_var }}"` will not work, do `:some-attr="some_context_var"` instead.

[cotton-dynamic-data]: https://django-cotton.com/docs/components#dynamic-attributes

##### Slots

The default slot is the content provided between the opening and closing tag of the component. This content will be provided as `{{ slot }}` to the component. More complex components can contain multiple slots using [named slots][cotton-named-slots]: in your component definition use `{{ some_slot_name }}`, and include the content inside `<c-slot name="some_slot_name">Some content</c-slot>`, which should be a direct child of the component call.

Putting it all together in one example:

```html
{# my_component.html #}

<c-vars some_list title="Hello!" />

<section>
    <h2>{{ title }}</h2>
    <div>{{ slot }}</div>
    <ul>
        {% for item in some_list %}
            <li>{{ item }}</li>
        {% endfor %}
    </ul>
    <div>{{ slot_name }}</div>
</section>
```

```html
{# view.html #}

<c-my-component
    title="This title overrides the default Hello!"
    :some_list="['first', 'second']"
>
    This content will be included in the first div
    <c-slot name="slot_name">Some content in the bottom div</c-slot>
</c-my-component>
```

For more advanced uses, please refer to Cotton's [docs][cotton] and [README][cotton-readme].

[cotton-named-slots]: https://django-cotton.com/docs/components#named-slots
[cotton-readme]: https://github.com/wrabit/django-cotton

##### Component Library

We made a [Component Library][library], and we want to keep it updated, so all new components should introduce a new entry in the library with the same four sections as all other entries: "Demo", "Props", "Slots" and "Code". Please include all four even if one or more are empty; this makes it explicit that they are indeed empty and not just missing.

The "Demo" section is to display the component in action, hopefully in a way that showcases most if not all of its features.

The "Props" section lists all component attributes declared in `<c-vars />`, with an "Optional" label when appropriate, and with a concise description of what it is and how to use it.

The "Slots" section lists all slots available within the component. Most components will only have a [default slot][cotton-components] or even none at all.

The "Code" section provides the actual code for the component Demo. Refer to other entries in the library for syntax, but note that you want to use HTML entities for reserved characters: for example, use `&lt;` instead of `<`, and `&gt;` instead of `>`.

[library]: https://www.courtlistener.com/components/
[cotton-components]: https://django-cotton.com/docs/components

##### Django Cotton Summary

- Components should be placed in the `templates/cotton` folder.
- Component filenames use snake_case, for example `my_component.html`.
- Components are called using kebab-case prefixed by 'c-', for example `<c-my-component />`.
- Declare component attributes with a single `<c-vars />` at the top of the component.
- Prepend ':' to the attribute name to pass dynamic data.
- Named slots are called with `<c-slot name="SLOT_NAME">Your content here</c-slot>`.
- Add all components to the Component Library.

---

#### AlpineJS

Coming soon...

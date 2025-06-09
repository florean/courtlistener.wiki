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

#### Django Cotton

Coming soon...

#### AlpineJS

Coming soon...

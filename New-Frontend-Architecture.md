## Overview

CourtListener is currently undergoing a comprehensive redesign of the entire front-end, with the main goal of improving user experience by enhancing both visual design and overall accessibility.

To do this, we're using an incremental approach by rolling out new pages one at a time behind a waffle flag (`use_new_design`). This means only users that have explicitly opted in can see the redesigned pages as they become available.

This is also an opportunity to improve DX and modernize our frontend stack, which is why we're using entirely different tools from those in current templates. Instead of using Bootstrap, DTL includes, and a lot of custom CSS, we're now using Tailwind CSS for styling, Django Cotton for components, and AlpineJS for interactivity. In this wiki you will find an explanation of how we're using each of these tools, and the reasoning behind it.

### Incremental approach

The incremental roll-out is managed transparently by the `IncrementalNewTemplateMiddleware`, which checks the waffle flag and if enabled, swaps the old template with the new one. To do this, we append `v2_` to the name of the template *exactly as it's referenced in the view*, which means if the template is referenced as `"help/index.html"`, then the new template should be in `"v2_help/index.html"`, **not** `"help/v2_index.html"`.

To help ensure the old and new templates remain in sync, we include a prominent notice at the very top of the legacy templates as we include their new version. This alerts devs that any changes must be reflected in both versions. Use the following format, updating the path to match the new template:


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

### New Stack

Coming soon...
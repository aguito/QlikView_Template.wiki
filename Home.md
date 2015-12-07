# Scope

As a part of our internal design methodology we have define a system control version inside Qlikview documents that allow end user understand what changes has made in a easy way.

I read some people do that as a comments in a specific script tab, but is only available for developement users and sometime this información is usefull for end user: what does change for the previos version?, why this object change? Who approve this change/new look? We think these are common question that can be response inside the document.

For best understanding, we allways add a SVC tab in the script, where we add some information about the project for the developers and an island with the next información:

...

This allow us add some details about the new features or improvements in every version developed. We use "v" prefix to avoid connection with common field names as fecha (date) or observaciones (comments). This table is static and not depends on filter in the document.

It's fully compatible with standard system versión software.

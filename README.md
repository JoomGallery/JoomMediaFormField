# JoomMediaFormField
System plugin for Joomla 5/6 and JoomGallery 4: adds a **Choose from JoomGallery** button to the Intro Image and Full Article Image fields of articles (backend and frontend editing).

The button opens the JoomGallery image picker. The chosen image's file path (detail version by default, configurable in the plugin options) is written into the normal Joomla media field, including size info, so the core preview and output keep working. No core files are overridden.

Requirements: JoomGallery 4.x with a local filesystem, and image folders reachable from the web.

Build an installable zip: `git archive --format=zip -o plg_system_joommediaformfield.zip HEAD` (or zip the repository contents).

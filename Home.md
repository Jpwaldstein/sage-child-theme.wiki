sage-child-theme Instructions:

*Note: This theme is meant to be used at the start of a project.

1. Install your parent theme;
2. Install sage-child-theme;
3. Replace "theme-child" with "[parent-theme-name]-child" or anything else really;
4. Navigate to 'style.css' and change 'template: sage' to 'template: [parent-theme-name]';
5. Navigate to assets/manifest.json and change ' "devUrl": "" ' to  "devUrl": "[your dev link]" ';

You are now ready to run through the standard sage process (npm install, bower install, gulp watch);
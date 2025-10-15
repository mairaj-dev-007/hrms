ASSETS FOLDER
=============

Place additional assets here:

FILES TO ADD:
-------------
1. floorplan.jpg/png - Floor plan image for navigation
2. logo.png - Your company/client logo
3. custom-icons/ - Custom hotspot icons (optional)
4. sounds/ - Background music or audio (optional)

FLOORPLAN:
----------
- Create a top-down floor plan image
- Mark locations where you want clickable areas
- Update js/config.js with marker coordinates (x, y percentages)
- Recommended size: 800x600 to 1200x900 pixels

Example config:
floorplan: {
    enabled: true,
    image: "assets/floorplan.jpg",
    markers: [
        { sceneId: "scene1", x: 30, y: 50 },  // 30% from left, 50% from top
        { sceneId: "scene2", x: 60, y: 50 }
    ]
}

LOGO:
-----
- PNG format with transparency recommended
- Recommended size: 200x60 to 400x120 pixels
- Will be displayed at top of viewer

CUSTOM ICONS:
-------------
If you want custom hotspot icons instead of default ones:
- Create SVG or PNG icons
- Size: 64x64 pixels minimum
- Update hotspot styles in js/app.js

This folder is optional - the tour will work without these assets.

# Icon workflow

1. Export an app icon and identify its package and launcher activity.
2. Use the original logo or a reliable public reference to draw a transparent icon in icons/src/.
3. Run tools/build_icons.py to render the art. Add the component mapping to icons/appfilter.json and run tools/build_pack.py.
4. Check the icon on dark grey and black backgrounds and compare it with its original.
5. Increment version.txt before publishing a release.

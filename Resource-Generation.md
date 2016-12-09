Resources like images for civilizations and researches, and language strings for most things, are generated automatically from the HD Edition source files. They're generated using the script in [`tools/makeResources.php`](https://github.com/goto-bus-stop/recanalyst/blob/master/tools/makeResources.php). To run it, enter the following in the command line:

```sh
composer run-script make-resources /path/to/SteamApps/common/Age2HD/
```

You need to have a recent version of HD Edition installed (4.6+, probably, but maybe an earlier version works too). You also need [Node.js](https://nodejs.org) to render the images.

The `make-resources` script uses the [Openage convert](https://github.com/SFTtech/openage/tree/master/openage/convert) library. It extracts data from the `empires2_x2_p1.dat` file, and renders images using the [slp-render](https://github.com/goto-bus-stop/slp-render) command line tool.
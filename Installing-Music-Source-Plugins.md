This guide will show you how to install a music source plugin. For this example, we'll install the [Soundcloud](https://github.com/csssuf/cshdj-soundcloud) plugin.

#### 1. Add the plugin's package.

You can use npm, or you can add the package directly to DJ's `node_modules` directory.

To install the Soundcloud package with npm, run this from the DJ directory:

    npm install git+https://github.com/csssuf/cshdj-soundcloud

#### 2. Enable the plugin in your config.

In config.js, under song_sources, type add the name of the package to external_modules.

Then, add it to results_format, mapped to a number of results DJ should show from that source.

Finally, if the plugin needs any configuration, add it to the configurations object.

Below is an example for `cshdj-soundcloud`:
```javascript
  song_sources: {
    // List of song source packages installed in the node_modules directory.
    external_modules: [
      'cshdj-soundcloud'
    ],

    // Optional configuration objects for a song source.
    configurations: {
      'cshdj-soundcloud': {
        auth: {
          client_id: 'ID',
          client_secret: 'SECRET'
        }
      }
    },

    // The order of song sources to display in search results, and the
    // maximum number of results to show per source.
    results_format: {
      upload: 6,
      'cshdj-soundcloud': 4
    }
  }
```

#### 3. Restart the server.

Everything should work! If the plugin fails to load, it should say why right in the output.
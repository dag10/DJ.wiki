Here are some solutions to common problems.

----------

##### DJ crashes with ENOENT error when transcoding a song.

You likely didn't install lame and ffmpeg.

---------

##### Song processing fails with error EXDEV when renaming a file.

Your system's temporary directory is located on a different volume, and Node [can't move files between devices](http://stackoverflow.com/a/21072354/3333841).

Choose a new location for DJ's temporary files that are on the same volume as your DJ installation, and launch node with the env variable TMPDIR set to this location.

Example:

    $ mkdir tmp
    $ env TMPDIR=./tmp node app.js
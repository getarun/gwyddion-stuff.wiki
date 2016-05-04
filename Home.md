Welcome to the gwyddion-stuff wiki!
___
##### This creates thumbnails for all .dat data in the given PATH
    PATH=~/Network/private/Promotion/Daten
    find $PATH -type f -name '*.dat*' -print0 | xargs -0 -n 1 gwyddion-thumbnailer --update tms large
Thumbnails wills be saved in ~/.thumbnails/normal/ and ~/.thumbnails/large/

You may have to restart Thunar/Nautilus afterwards
___